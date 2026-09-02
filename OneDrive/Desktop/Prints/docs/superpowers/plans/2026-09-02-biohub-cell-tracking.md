# Biohub Cell Tracking Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a competitive Kaggle submission for the Biohub Cell Tracking competition by forking the royerlab baseline, training to convergence locally, and deploying inference on Kaggle.

**Architecture:** Fork royerlab's 3D U-Net + cross-attention transformer baseline. Train jointly on detection + linking with sparse GT masking. Predict via sliding-window inference with optional ILP post-processing. Export GEFF → CSV for Kaggle submission.

**Tech Stack:** Python 3.12, PyTorch (CUDA), tracksdata, zarr, scipy, uv (package manager)

## Global Constraints

- Python >=3.11, <3.14
- torch >=2.9.1 with CUDA support
- Kaggle notebook runtime ≤ 12 hours, no internet access
- Node matching distance threshold: 7 µm
- Spatial scale: Z=1.625 µm/px, Y/X=0.40625 µm/px
- Submission CSV columns: dataset, row_type, node_id, t, z, y, x, source_id, target_id
- All trained weights must be uploadable as a Kaggle dataset (<20GB)

---

### Task 1: Clone Baseline and Set Up Local Environment

**Files:**
- Create: `biohub-cell-tracking/` (new project directory, cloned from royerlab)
- Create: `biohub-cell-tracking/.env` (local config)

**Interfaces:**
- Consumes: nothing
- Produces: Working Python environment with all dependencies installable via `uv sync`

- [ ] **Step 1: Clone the royerlab baseline repository**

```bash
cd C:\Users\dell\OneDrive\Desktop\Prints
git clone https://github.com/royerlab/kaggle-cell-tracking-competition.git biohub-cell-tracking
cd biohub-cell-tracking
```

- [ ] **Step 2: Set up Python environment with uv**

```bash
cd C:\Users\dell\OneDrive\Desktop\Prints\biohub-cell-tracking
uv sync
```

This installs all dependencies from `pyproject.toml`: torch, tracksdata, zarr, scipy, tqdm.

- [ ] **Step 3: Verify CUDA is available in the project env**

```bash
cd C:\Users\dell\OneDrive\Desktop\Prints\biohub-cell-tracking
uv run python -c "import torch; print(f'CUDA: {torch.cuda.is_available()}'); print(f'GPU: {torch.cuda.get_device_name(0)}') if torch.cuda.is_available() else print('CPU only')"
```

Expected: `CUDA: True` and GPU name printed. If `CUDA: False`, install CUDA-enabled PyTorch:

```bash
uv pip install torch --index-url https://download.pytorch.org/whl/cu124
```

- [ ] **Step 4: Verify all imports work**

```bash
cd C:\Users\dell\OneDrive\Desktop\Prints\biohub-cell-tracking
uv run python -c "
from tracking_cellmot.models import TemporalUNet3D, SimpleNodeTransformer
from tracking_cellmot.io import open_dataset
from tracking_cellmot.metrics import evaluate
import zarr
import tracksdata as td
print('All imports OK')
"
```

Expected: `All imports OK`

- [ ] **Step 5: Commit the initial clone**

```bash
cd C:\Users\dell\OneDrive\Desktop\Prints\biohub-cell-tracking
git status
```

The clone is already a git repo with history. No commit needed unless we modify files.

---

### Task 2: Download Competition Data and Verify Loading

**Files:**
- Create: `biohub-cell-tracking/data/` (symlink or directory with competition data)

**Interfaces:**
- Consumes: Working environment from Task 1
- Produces: Training data accessible at `biohub-cell-tracking/data/train/`, loadable via `open_dataset()`

- [ ] **Step 1: Download competition data via Kaggle API**

```bash
pip install kaggle
kaggle competitions download -c biohub-cell-tracking-during-development -p C:\Users\dell\OneDrive\Desktop\Prints\biohub-cell-tracking\data
```

Note: The dataset is very large (~0.5 TB uncompressed). If disk space is limited, download only one training dataset first for development:

```bash
kaggle competitions download -c biohub-cell-tracking-during-development -p C:\Users\dell\OneDrive\Desktop\Prints\biohub-cell-tracking\data -f train
```

- [ ] **Step 2: Extract and verify the data structure**

```bash
cd C:\Users\dell\OneDrive\Desktop\Prints\biohub-cell-tracking
ls data/train/
```

Expected: directories containing `{name}.zarr` and `{name}.geff` file pairs.

- [ ] **Step 3: Verify data loading with the baseline IO**

```bash
cd C:\Users\dell\OneDrive\Desktop\Prints\biohub-cell-tracking
uv run python -c "
from tracking_cellmot.io import open_dataset
import os

train_dir = 'data/train'
datasets = [d for d in os.listdir(train_dir) if os.path.isdir(os.path.join(train_dir, d)) and d.endswith('.zarr')]
print(f'Found {len(datasets)} training datasets')

# Load first dataset
first = datasets[0].replace('.zarr', '')
ds = open_dataset(os.path.join(train_dir, first), normalize=True, require_tracks=True)
print(f'Dataset: {first}')
print(f'Shape: {ds.image.shape}')  # (T, Z, Y, X)
print(f'Scale: {ds.scale}')
print(f'Tracks: {ds.tracks}')
print(f'Num nodes: {len(list(ds.tracks.nodes()))}')
print(f'Num edges: {len(list(ds.tracks.edges()))}')
"
```

Expected: Dataset loads, shape printed as (T, Z, Y, X), node/edge counts shown.

- [ ] **Step 4: Record dataset dimensions for reference**

Note the output from Step 3 — the exact T, Z, Y, X dimensions and node/edge counts. These inform batch size and memory planning.

---

### Task 3: Run Baseline Training (Split 0, 3 Epochs — Smoke Test)

**Files:**
- Modify: nothing (use existing scripts as-is)
- Create: `biohub-cell-tracking/weights/baseline/split_0/` (auto-created by training)

**Interfaces:**
- Consumes: Data from Task 2, environment from Task 1
- Produces: Trained model weights at `weights/baseline/split_0/edge_predictor_best.pth` and `config.json`

- [ ] **Step 1: Run a 3-epoch smoke test to verify training works**

```bash
cd C:\Users\dell\OneDrive\Desktop\Prints\biohub-cell-tracking
uv run python scripts/train_unet_transformer.py \
    --data-dir data/train \
    --split 0 \
    --epochs 3 \
    --batch-size 8 \
    --lr 1e-4 \
    --unet-out-channels 32 \
    --unet-layers 32,64,128 \
    --downsample 1,4,4
```

Expected: Training starts, logs per-epoch loss and metrics (edge loss, accuracy, recall). Should complete in 5-15 minutes for 3 epochs.

- [ ] **Step 2: Verify checkpoint was saved**

```bash
cd C:\Users\dell\OneDrive\Desktop\Prints\biohub-cell-tracking
ls -la predictions/*/baseline/split_0/ 2>/dev/null || ls -la weights/ 2>/dev/null
```

Look for `edge_predictor_best.pth` and `config.json`. The exact path depends on the script's output directory logic — check the training log output for "Saved best model" messages.

- [ ] **Step 3: If VRAM overflows, reduce batch size**

If Step 1 fails with CUDA OOM, retry with smaller batch:

```bash
cd C:\Users\dell\OneDrive\Desktop\Prints\biohub-cell-tracking
uv run python scripts/train_unet_transformer.py \
    --data-dir data/train \
    --split 0 \
    --epochs 3 \
    --batch-size 4 \
    --lr 1e-4
```

If still OOM, increase downsample: `--downsample 2,4,4`

---

### Task 4: Run Baseline Prediction and Evaluation (Split 0)

**Files:**
- Create: `biohub-cell-tracking/predictions/*/baseline/split_0/*.geff` (auto-created)

**Interfaces:**
- Consumes: Trained weights from Task 3
- Produces: Predicted GEFF files + local evaluation scores (edge Jaccard, division Jaccard)

- [ ] **Step 1: Run prediction on split 0 validation set**

```bash
cd C:\Users\dell\OneDrive\Desktop\Prints\biohub-cell-tracking
uv run python scripts/predict_unet_transformer.py \
    --method baseline \
    --split 0 \
    --det-threshold 0.99
```

Expected: Generates `.geff` prediction files for each validation dataset.

- [ ] **Step 2: Evaluate predictions against ground truth**

```bash
cd C:\Users\dell\OneDrive\Desktop\Prints\biohub-cell-tracking
uv run python scripts/evaluate.py \
    --pred-dir predictions/*/baseline/split_0 \
    --gt-dir data/train
```

Expected: Prints per-dataset and aggregate metrics:
- Edge TP/FP/FN counts
- Edge Jaccard
- Division TP/FP/FN counts  
- Division Jaccard
- Combined score

Record these numbers — they are the **baseline score** to beat.

- [ ] **Step 3: Convert predictions to CSV and validate round-trip**

```bash
cd C:\Users\dell\OneDrive\Desktop\Prints\biohub-cell-tracking
uv run python scripts/geffs_to_csv.py \
    --pred-dir predictions/*/baseline/split_0 \
    --output submission_test.csv

# Validate the CSV format
head -5 submission_test.csv
```

Expected: CSV with correct columns: `dataset,row_type,node_id,t,z,y,x,source_id,target_id`. Node rows have coordinates, edge rows have source/target IDs.

- [ ] **Step 4: Round-trip validation**

```bash
cd C:\Users\dell\OneDrive\Desktop\Prints\biohub-cell-tracking
uv run python scripts/csv_to_geffs.py \
    --csv submission_test.csv \
    --output-dir predictions_roundtrip/
```

Expected: Reconstructed GEFF files that re-evaluate to identical scores as Step 2.

---

### Task 5: Train to Convergence (Split 0, 50 Epochs)

**Files:**
- Create: `biohub-cell-tracking/weights/converged/split_0/` (trained weights)

**Interfaces:**
- Consumes: Data from Task 2, confirmed working training from Task 3
- Produces: Converged model weights, training logs showing plateau

- [ ] **Step 1: Launch 50-epoch training run**

```bash
cd C:\Users\dell\OneDrive\Desktop\Prints\biohub-cell-tracking
uv run python scripts/train_unet_transformer.py \
    --data-dir data/train \
    --split 0 \
    --epochs 50 \
    --batch-size 8 \
    --lr 1e-4 \
    --unet-out-channels 32 \
    --unet-layers 32,64,128 \
    --downsample 1,4,4
```

This will take several hours. Monitor the logs for:
- Edge loss decreasing over epochs
- Accuracy and recall improving
- Best model checkpoint saves

- [ ] **Step 2: Evaluate converged model**

```bash
cd C:\Users\dell\OneDrive\Desktop\Prints\biohub-cell-tracking
uv run python scripts/predict_unet_transformer.py \
    --method converged \
    --split 0 \
    --det-threshold 0.99

uv run python scripts/evaluate.py \
    --pred-dir predictions/*/converged/split_0 \
    --gt-dir data/train
```

Expected: Scores significantly better than the 3-epoch baseline from Task 4.

- [ ] **Step 3: Compare baseline vs converged scores**

Record both scores side-by-side:

| Metric | 3-epoch baseline | 50-epoch converged |
|---|---|---|
| Edge Jaccard | ? | ? |
| Adjusted Edge Jaccard | ? | ? |
| Division Jaccard | ? | ? |
| Combined Score | ? | ? |

If converged is not meaningfully better, check if training loss plateaued early — may need to adjust LR or architecture.

---

### Task 6: Hyperparameter Sweep — Detection Threshold

**Files:**
- Create: `biohub-cell-tracking/scripts/sweep_det_threshold.py`

**Interfaces:**
- Consumes: Converged weights from Task 5
- Produces: Optimal `det_threshold` value, saved to `configs/best_hparams.json`

- [ ] **Step 1: Write the detection threshold sweep script**

Create `biohub-cell-tracking/scripts/sweep_det_threshold.py`:

```python
"""Sweep detection threshold on converged model to find optimal operating point."""
import argparse
import json
import subprocess
import sys
from pathlib import Path


def run_predict_and_evaluate(
    method: str,
    split: int,
    det_threshold: float,
    data_dir: str,
    weights: str | None = None,
) -> dict:
    pred_method = f"{method}_det{det_threshold:.2f}"
    predict_cmd = [
        sys.executable, "scripts/predict_unet_transformer.py",
        "--method", pred_method,
        "--split", str(split),
        "--det-threshold", str(det_threshold),
    ]
    if weights:
        predict_cmd.extend(["--weights", weights])

    subprocess.run(predict_cmd, check=True, capture_output=True, text=True)

    eval_cmd = [
        sys.executable, "scripts/evaluate.py",
        "--pred-dir", f"predictions/*/{pred_method}/split_{split}",
        "--gt-dir", data_dir,
    ]
    result = subprocess.run(eval_cmd, check=True, capture_output=True, text=True)
    return {"threshold": det_threshold, "output": result.stdout}


def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("--method", default="converged")
    parser.add_argument("--split", type=int, default=0)
    parser.add_argument("--data-dir", default="data/train")
    parser.add_argument("--weights", default=None)
    parser.add_argument(
        "--thresholds",
        default="0.5,0.7,0.8,0.9,0.95,0.99",
        help="Comma-separated thresholds to try",
    )
    args = parser.parse_args()

    thresholds = [float(t) for t in args.thresholds.split(",")]
    results = []

    for thresh in thresholds:
        print(f"\n{'='*60}")
        print(f"Testing det_threshold = {thresh}")
        print(f"{'='*60}")
        try:
            result = run_predict_and_evaluate(
                args.method, args.split, thresh, args.data_dir, args.weights
            )
            results.append(result)
            print(result["output"])
        except subprocess.CalledProcessError as e:
            print(f"FAILED at threshold {thresh}: {e.stderr}")

    print("\n\nSUMMARY")
    print("=" * 60)
    for r in results:
        print(f"Threshold {r['threshold']:.2f}:")
        print(r["output"])
        print()

    output_path = Path("configs/best_hparams.json")
    output_path.parent.mkdir(parents=True, exist_ok=True)
    with open(output_path, "w") as f:
        json.dump({"det_threshold_sweep": results}, f, indent=2)
    print(f"Results saved to {output_path}")


if __name__ == "__main__":
    main()
```

- [ ] **Step 2: Run the threshold sweep**

```bash
cd C:\Users\dell\OneDrive\Desktop\Prints\biohub-cell-tracking
uv run python scripts/sweep_det_threshold.py \
    --method converged \
    --split 0 \
    --data-dir data/train \
    --thresholds 0.5,0.7,0.8,0.9,0.95,0.99
```

Expected: Each threshold produces different TP/FP/FN counts. Lower thresholds detect more cells (higher recall) but may trigger the node over-prediction penalty.

- [ ] **Step 3: Select optimal threshold and save**

Update `configs/best_hparams.json` with the threshold that maximizes the combined score (`adjusted_edge_jaccard + 0.1 * division_jaccard`).

```bash
cd C:\Users\dell\OneDrive\Desktop\Prints\biohub-cell-tracking
cat configs/best_hparams.json
```

- [ ] **Step 4: Commit sweep script and results**

```bash
cd C:\Users\dell\OneDrive\Desktop\Prints\biohub-cell-tracking
git add scripts/sweep_det_threshold.py configs/best_hparams.json
git commit -m "feat: add detection threshold sweep, save optimal config"
```

---

### Task 7: Enable ILP Post-Processing and TTA

**Files:**
- Modify: nothing (use existing CLI flags)
- Update: `configs/best_hparams.json`

**Interfaces:**
- Consumes: Converged weights from Task 5, optimal threshold from Task 6
- Produces: ILP-optimized predictions, updated best score

- [ ] **Step 1: Run prediction with ILP enabled**

Use the best threshold from Task 6 (replace `BEST_THRESH` below):

```bash
cd C:\Users\dell\OneDrive\Desktop\Prints\biohub-cell-tracking
uv run python scripts/predict_unet_transformer.py \
    --method converged_ilp \
    --split 0 \
    --det-threshold BEST_THRESH \
    --use-ilp \
    --ilp-edge-weight -1.0 \
    --ilp-appearance-weight 0.1 \
    --ilp-disappearance-weight 0.1 \
    --ilp-division-weight 1.0
```

Note the runtime — if ILP takes more than 10 minutes per dataset, it may be too slow for Kaggle's 12h budget on the full test set.

- [ ] **Step 2: Evaluate ILP results**

```bash
cd C:\Users\dell\OneDrive\Desktop\Prints\biohub-cell-tracking
uv run python scripts/evaluate.py \
    --pred-dir predictions/*/converged_ilp/split_0 \
    --gt-dir data/train
```

Expected: Better edge Jaccard than greedy assignment (ILP enforces flow consistency). Division Jaccard may also improve.

- [ ] **Step 3: Test with TTA enabled (if predict script supports --tta flag)**

Check the predict script for TTA options:

```bash
cd C:\Users\dell\OneDrive\Desktop\Prints\biohub-cell-tracking
uv run python scripts/predict_unet_transformer.py --help | grep -i tta
```

If supported, run with TTA + ILP:

```bash
uv run python scripts/predict_unet_transformer.py \
    --method converged_ilp_tta \
    --split 0 \
    --det-threshold BEST_THRESH \
    --use-ilp \
    --tta
```

Evaluate and compare all variants.

- [ ] **Step 4: Record comparison table**

| Variant | Edge J | Adj Edge J | Div J | Combined | Runtime |
|---|---|---|---|---|---|
| Greedy (Task 5) | ? | ? | ? | ? | ? |
| + Optimal threshold | ? | ? | ? | ? | ? |
| + ILP | ? | ? | ? | ? | ? |
| + ILP + TTA | ? | ? | ? | ? | ? |

- [ ] **Step 5: Update best_hparams.json with winning config**

```bash
cd C:\Users\dell\OneDrive\Desktop\Prints\biohub-cell-tracking
cat > configs/best_hparams.json << 'ENDJSON'
{
  "det_threshold": BEST_THRESH,
  "use_ilp": true_or_false,
  "use_tta": true_or_false,
  "ilp_edge_weight": -1.0,
  "ilp_appearance_weight": 0.1,
  "ilp_disappearance_weight": 0.1,
  "ilp_division_weight": 1.0
}
ENDJSON
git add configs/best_hparams.json
git commit -m "feat: record best hyperparameters after ILP/TTA sweep"
```

---

### Task 8: Build Kaggle Submission Notebook

**Files:**
- Create: `biohub-cell-tracking/notebooks/submission.ipynb`

**Interfaces:**
- Consumes: Trained weights (uploaded as Kaggle dataset), best hyperparameters from Task 7
- Produces: Valid `submission.csv` file in the Kaggle output directory

- [ ] **Step 1: Create the submission notebook as a Python script (easier to edit)**

Create `biohub-cell-tracking/notebooks/submission.py`:

```python
"""
Kaggle submission notebook for Biohub Cell Tracking.
Convert to .ipynb for Kaggle upload, or run as Kaggle script.

Expected Kaggle environment:
- GPU: P100/T4 (16GB VRAM)
- Runtime: ≤12 hours
- No internet access
- Model weights uploaded as a Kaggle dataset
"""
import os
import sys
import json
import time
from pathlib import Path

# --- PATHS ---
# On Kaggle, competition data is at:
KAGGLE_DATA = Path("/kaggle/input/biohub-cell-tracking-during-development")
# Model weights uploaded as dataset:
WEIGHTS_DIR = Path("/kaggle/input/biohub-cell-tracking-weights")
# Output directory:
OUTPUT_DIR = Path("/kaggle/working")

# --- INSTALL DEPENDENCIES ---
# tracksdata is not in Kaggle's default env, install from the repo
os.system("pip install -q git+https://github.com/royerlab/tracksdata@main")

# Add source to path
REPO_DIR = WEIGHTS_DIR / "repo"
if REPO_DIR.exists():
    sys.path.insert(0, str(REPO_DIR / "src"))
else:
    os.system("pip install -q git+https://github.com/royerlab/kaggle-cell-tracking-competition@main")

import torch
import numpy as np
from tracking_cellmot.io import open_dataset
from tracking_cellmot.models import TemporalUNet3D, SimpleNodeTransformer

# --- LOAD CONFIG ---
config_path = WEIGHTS_DIR / "config.json"
with open(config_path) as f:
    config = json.load(f)

hparams_path = WEIGHTS_DIR / "best_hparams.json"
if hparams_path.exists():
    with open(hparams_path) as f:
        hparams = json.load(f)
else:
    hparams = {"det_threshold": 0.99, "use_ilp": False, "use_tta": False}

print(f"Config: {config}")
print(f"Hparams: {hparams}")

# --- LOAD MODEL ---
weights_path = WEIGHTS_DIR / "edge_predictor_best.pth"
# Model construction depends on the training script's UNetNodeTransformer class.
# Import it from the repo or reconstruct from config.
from scripts.train_unet_transformer import UNetNodeTransformer

model = UNetNodeTransformer(config)
state_dict = torch.load(weights_path, map_location="cuda", weights_only=True)
model.load_state_dict(state_dict)
model = model.cuda().eval()
print("Model loaded successfully")

# --- FIND TEST DATASETS ---
test_dir = KAGGLE_DATA / "test"
test_datasets = sorted([
    d.stem for d in test_dir.iterdir()
    if d.is_dir() and d.suffix == ".zarr"
])
print(f"Found {len(test_datasets)} test datasets: {test_datasets}")

# --- PREDICT ---
import tracksdata as td
from scripts.predict_unet_transformer import predict_dataset  # or inline

all_nodes = []
all_edges = []

for ds_name in test_datasets:
    print(f"\nProcessing {ds_name}...")
    t_start = time.time()

    ds = open_dataset(str(test_dir / ds_name), normalize=True, require_tracks=False)
    print(f"  Shape: {ds.image.shape}")

    # Run prediction (detection + linking)
    # This uses the predict script's logic internally
    graph = predict_dataset(model, ds, config, hparams)

    # Collect nodes
    for node_id in graph.nodes():
        attrs = graph.node_attrs(node_id)
        all_nodes.append({
            "dataset": ds_name,
            "row_type": "node",
            "node_id": node_id,
            "t": attrs["t"],
            "z": attrs["z"],
            "y": attrs["y"],
            "x": attrs["x"],
        })

    # Collect edges
    for src, tgt in graph.edges():
        all_edges.append({
            "dataset": ds_name,
            "row_type": "edge",
            "source_id": src,
            "target_id": tgt,
        })

    elapsed = time.time() - t_start
    print(f"  {len(list(graph.nodes()))} nodes, {len(list(graph.edges()))} edges in {elapsed:.1f}s")

# --- WRITE SUBMISSION CSV ---
import csv

submission_path = OUTPUT_DIR / "submission.csv"
with open(submission_path, "w", newline="") as f:
    writer = csv.DictWriter(f, fieldnames=[
        "dataset", "row_type", "node_id", "t", "z", "y", "x", "source_id", "target_id"
    ])
    writer.writeheader()
    for node in all_nodes:
        writer.writerow({
            "dataset": node["dataset"],
            "row_type": "node",
            "node_id": node["node_id"],
            "t": node["t"],
            "z": node["z"],
            "y": node["y"],
            "x": node["x"],
            "source_id": "",
            "target_id": "",
        })
    for edge in all_edges:
        writer.writerow({
            "dataset": edge["dataset"],
            "row_type": "edge",
            "node_id": "",
            "t": "",
            "z": "",
            "y": "",
            "x": "",
            "source_id": edge["source_id"],
            "target_id": edge["target_id"],
        })

print(f"\nSubmission written to {submission_path}")
print(f"Total nodes: {len(all_nodes)}, Total edges: {len(all_edges)}")

# Sanity check
import pandas as pd
df = pd.read_csv(submission_path)
print(f"CSV shape: {df.shape}")
print(f"Datasets in submission: {df['dataset'].unique()}")
print(f"Row types: {df['row_type'].value_counts().to_dict()}")
```

- [ ] **Step 2: Test the notebook locally on one training dataset (pretending it's test)**

```bash
cd C:\Users\dell\OneDrive\Desktop\Prints\biohub-cell-tracking
uv run python notebooks/submission.py
```

This will fail because paths are Kaggle-specific. Create a local test wrapper:

```bash
cd C:\Users\dell\OneDrive\Desktop\Prints\biohub-cell-tracking
uv run python -c "
# Quick local test: verify CSV generation logic
import csv
from pathlib import Path

# Fake some node/edge data
nodes = [{'dataset': 'test_ds', 'node_id': 0, 't': 1, 'z': 50, 'y': 100, 'x': 200}]
edges = [{'dataset': 'test_ds', 'source_id': 0, 'target_id': 1}]

out = Path('submission_local_test.csv')
with open(out, 'w', newline='') as f:
    w = csv.DictWriter(f, fieldnames=['dataset','row_type','node_id','t','z','y','x','source_id','target_id'])
    w.writeheader()
    for n in nodes:
        w.writerow({'dataset':n['dataset'],'row_type':'node','node_id':n['node_id'],'t':n['t'],'z':n['z'],'y':n['y'],'x':n['x'],'source_id':'','target_id':''})
    for e in edges:
        w.writerow({'dataset':e['dataset'],'row_type':'edge','node_id':'','t':'','z':'','y':'','x':'','source_id':e['source_id'],'target_id':e['target_id']})
print(open(out).read())
print('CSV format verified OK')
"
```

Expected output:
```
dataset,row_type,node_id,t,z,y,x,source_id,target_id
test_ds,node,0,1,50,100,200,,
test_ds,edge,,,,,,,0,1
CSV format verified OK
```

- [ ] **Step 3: Commit the submission notebook**

```bash
cd C:\Users\dell\OneDrive\Desktop\Prints\biohub-cell-tracking
git add notebooks/submission.py
git commit -m "feat: add Kaggle submission notebook"
```

---

### Task 9: Package Weights and Submit to Kaggle

**Files:**
- Create: `biohub-cell-tracking/scripts/package_weights.py`

**Interfaces:**
- Consumes: Trained weights from Task 5, best hparams from Task 7, submission notebook from Task 8
- Produces: Kaggle dataset with weights + first leaderboard submission

- [ ] **Step 1: Write the weights packaging script**

Create `biohub-cell-tracking/scripts/package_weights.py`:

```python
"""Package model weights and config for upload as a Kaggle dataset."""
import argparse
import json
import shutil
from pathlib import Path


def package(weights_dir: str, config_path: str, hparams_path: str, output_dir: str):
    out = Path(output_dir)
    out.mkdir(parents=True, exist_ok=True)

    # Copy weights
    for f in Path(weights_dir).glob("*.pth"):
        shutil.copy2(f, out / f.name)
        print(f"Copied {f.name}")

    # Copy config
    shutil.copy2(config_path, out / "config.json")
    print("Copied config.json")

    # Copy hparams
    if Path(hparams_path).exists():
        shutil.copy2(hparams_path, out / "best_hparams.json")
        print("Copied best_hparams.json")

    # Copy source code (needed for model class definitions)
    repo_out = out / "repo"
    if repo_out.exists():
        shutil.rmtree(repo_out)
    shutil.copytree("src", repo_out / "src")
    shutil.copytree("scripts", repo_out / "scripts")
    print("Copied source code")

    # Summary
    total_size = sum(f.stat().st_size for f in out.rglob("*") if f.is_file())
    print(f"\nPackaged to {out} ({total_size / 1e6:.1f} MB)")


if __name__ == "__main__":
    parser = argparse.ArgumentParser()
    parser.add_argument("--weights-dir", required=True)
    parser.add_argument("--config", required=True)
    parser.add_argument("--hparams", default="configs/best_hparams.json")
    parser.add_argument("--output", default="kaggle_weights_package")
    args = parser.parse_args()
    package(args.weights_dir, args.config, args.hparams, args.output)
```

- [ ] **Step 2: Package the weights**

Replace the paths with the actual weights location from Task 5:

```bash
cd C:\Users\dell\OneDrive\Desktop\Prints\biohub-cell-tracking
uv run python scripts/package_weights.py \
    --weights-dir weights/converged/split_0 \
    --config weights/converged/split_0/config.json \
    --hparams configs/best_hparams.json \
    --output kaggle_weights_package
```

Expected: `kaggle_weights_package/` directory with weights, config, hparams, and source code.

- [ ] **Step 3: Upload weights as Kaggle dataset**

```bash
cd C:\Users\dell\OneDrive\Desktop\Prints\biohub-cell-tracking

# Create dataset metadata
cat > kaggle_weights_package/dataset-metadata.json << 'EOF'
{
  "title": "Biohub Cell Tracking Weights",
  "id": "sivapnlr80/biohub-cell-tracking-weights",
  "licenses": [{"name": "CC0-1.0"}]
}
EOF

kaggle datasets create -p kaggle_weights_package
```

- [ ] **Step 4: Create and submit the Kaggle notebook**

On Kaggle:
1. Create a new notebook in the competition
2. Add `sivapnlr80/biohub-cell-tracking-weights` as a data source
3. Paste the content of `notebooks/submission.py`
4. Enable GPU accelerator
5. Submit

- [ ] **Step 5: Verify submission appears on leaderboard**

Check the competition leaderboard for your submission score. Record it.

- [ ] **Step 6: Commit packaging script**

```bash
cd C:\Users\dell\OneDrive\Desktop\Prints\biohub-cell-tracking
git add scripts/package_weights.py
git commit -m "feat: add weight packaging for Kaggle upload"
```

---

### Task 10: Iterate — Train All Folds and Optimize

**Files:**
- Create: `biohub-cell-tracking/scripts/train_all_folds.sh`
- Update: `configs/best_hparams.json`

**Interfaces:**
- Consumes: Everything from Tasks 1-9
- Produces: Multi-fold weights, improved leaderboard score

- [ ] **Step 1: Write the multi-fold training script**

Create `biohub-cell-tracking/scripts/train_all_folds.sh`:

```bash
#!/bin/bash
set -e

DATA_DIR="data/train"
EPOCHS=50
BATCH_SIZE=8
LR=1e-4

for SPLIT in 0 1 2 3 4; do
    echo "=========================================="
    echo "Training split ${SPLIT}"
    echo "=========================================="
    uv run python scripts/train_unet_transformer.py \
        --data-dir "$DATA_DIR" \
        --split "$SPLIT" \
        --epochs "$EPOCHS" \
        --batch-size "$BATCH_SIZE" \
        --lr "$LR" \
        --unet-out-channels 32 \
        --unet-layers 32,64,128 \
        --downsample 1,4,4
done

echo "All folds trained."
```

- [ ] **Step 2: Train all folds**

```bash
cd C:\Users\dell\OneDrive\Desktop\Prints\biohub-cell-tracking
bash scripts/train_all_folds.sh
```

This will take several hours (5× the single-fold time). Can be run overnight.

- [ ] **Step 3: Evaluate each fold and pick the best**

```bash
cd C:\Users\dell\OneDrive\Desktop\Prints\biohub-cell-tracking
for SPLIT in 0 1 2 3 4; do
    echo "=== Split $SPLIT ==="
    uv run python scripts/predict_unet_transformer.py \
        --method converged_full \
        --split $SPLIT \
        --det-threshold BEST_THRESH

    uv run python scripts/evaluate.py \
        --pred-dir predictions/*/converged_full/split_$SPLIT \
        --gt-dir data/train
done
```

- [ ] **Step 4: Repackage best fold weights and resubmit**

Repeat Task 9 Steps 2-5 with the best fold's weights.

- [ ] **Step 5: Commit multi-fold training script**

```bash
cd C:\Users\dell\OneDrive\Desktop\Prints\biohub-cell-tracking
git add scripts/train_all_folds.sh
git commit -m "feat: add multi-fold training script"
```
