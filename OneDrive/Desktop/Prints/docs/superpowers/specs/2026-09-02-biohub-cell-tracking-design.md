# Biohub Cell Tracking — Extended Baseline Design

## Competition Summary

- **Competition**: [Biohub - Cell Tracking During Development](https://www.kaggle.com/competitions/biohub-cell-tracking-during-development)
- **Prize**: $60,000 | **Entry deadline**: September 22, 2026
- **Task**: Detect cells, track across frames, identify divisions in 3D+time zebrafish microscopy
- **Data**: OME-Zarr volumes + `.geff` graph annotations, spatial scale 1.625 µm/px (Z), 0.40625 µm/px (Y,X)
- **Score**: `adjusted_edge_jaccard + 0.1 × division_jaccard`
- **Constraint**: Kaggle notebook ≤ 12h, no internet, pretrained models allowed
- **Goal**: Top 20% (competitive submission)

## Approach

Fork and extend the [royerlab official baseline](https://github.com/royerlab/kaggle-cell-tracking-competition). The organizers explicitly state their released weights are undertrained. The architecture (3D U-Net + cross-attention transformer) is purpose-built for this data format and sparse-label regime.

## Architecture

```
Input: OME-Zarr (T, Z, Y, X)
  │
  ▼
[TemporalUNet3D] ── 3D encoder with temporal attention
  │                   on consecutive frame pairs
  ├─→ Detection head (Conv3d → sigmoid heatmap)
  │     └─→ Local-max suppression → cell centroids (t,z,y,x)
  │
  ▼
[Feature Indexing] ── pool UNet features at detected centroids
  │                    + sinusoidal positional embeddings (32-dim)
  ▼
[SimpleNodeTransformer] ── cross-attention edge predictor
  │                         scores every (t, t+1) node pair
  ▼
[Post-processing]
  ├─→ Greedy assignment (max_parents=1, max_children=2)
  ├─→ ILP solver (optional, flow-consistent global optimization)
  └─→ Division detection (nodes with 2 outgoing edges)
  │
  ▼
Output: GEFF → CSV (nodes + edges)
```

## What We Keep From Baseline

- `TemporalUNet3D` — 3D encoder with temporal attention
- `SimpleNodeTransformer` — cross-attention edge predictor
- Joint detection+linking training loop (handles sparse GT via masked loss)
- `tracksdata` library for graph I/O and evaluation
- Sliding-window inference over video frames
- Augmentations (brightness, flips)

## What We Improve

### 1. Training to Convergence
Baseline shipped undertrained. We train 50-100 epochs with proper LR scheduling on local GPU.

### 2. Hyperparameter Tuning
| Parameter | Baseline | Sweep Range | Rationale |
|---|---|---|---|
| `det_threshold` | 0.99 | 0.5–0.99 | Controls recall vs. node over-prediction penalty |
| `det_neg_weight` | 0.01 | 0.005–0.05 | Balances positive/negative voxels in detection loss |
| `det_loss_weight` | 1.0 | 0.1–10.0 | Detection vs. edge loss balance |
| `pool_kernel_um` | 5.0 | 3.0–7.0 | Non-max suppression radius in microns |
| `unet_out_channels` | 32 | 32, 64 | Feature richness vs. memory |

### 3. Test-Time Augmentation
Flip along Y and X axes (not Z due to anisotropy), average logits across 4 orientations. Already implemented in predict script, just needs enabling.

### 4. ILP Post-Processing
The predict script has `--use-ilp` for globally-consistent tracking via flow optimization (tracksdata ILP solver). Enforces flow conservation — each cell has at most 1 parent and at most 2 children. Tunable weights:
- `ilp_edge_weight`: -1.0 (higher magnitude favors confident edges)
- `ilp_appearance_weight`: 0.1 (cost of track starting)
- `ilp_disappearance_weight`: 0.1 (cost of track ending)
- `ilp_division_weight`: 1.0 (cost of division events)

### 5. Division-Aware Tuning
Division Jaccard contributes 0.1× to final score. Tune:
- `max_children_per_node=2` (already default)
- ILP division weight to balance false positive divisions vs. missed ones
- Local topology validation matching the scoring window (grandparent→parent→children→grandchildren)

## Evaluation Metrics (Local Validation)

### Adjusted Edge Jaccard
```
edge_jaccard = TP / (TP + FP + FN)
adjusted = max(0, edge_jaccard × (1 − 0.1 × (T_pred − T_true) / T_true))
```
- Node matching: optimal bipartite assignment within 7 µm centroid distance
- Edge TP: both endpoints match GT nodes connected by a GT edge
- Penalty for predicting too many nodes

### Division Jaccard
```
division_jaccard = TP / (TP + FP + FN)
```
- Local window: grandparent → dividing parent → children → grandchildren
- Permits fork ±1 timepoint from GT split
- Requires: parent anchor + two distinct daughter branches + correct topology

### Final Score
```
score = adjusted_edge_jaccard + 0.1 × division_jaccard
```
Micro-averaged across all test videos.

## Training Strategy

### Compute
- **Local**: RTX 3080/3090 class GPU (12-24GB VRAM)
- **Kaggle**: Inference-only notebook with uploaded weights

### Training Plan
1. **Phase 1 — Single fold**: Train split 0, 50 epochs, default hyperparams except longer training. Validate locally. Target: working submission on leaderboard.
2. **Phase 2 — Hyperparameter sweep**: Tune detection threshold and loss weights on split 0. Find optimal operating point on the recall-vs-penalty curve.
3. **Phase 3 — Full CV**: Train all folds (0-4) with best hyperparams. Ensemble or pick best fold.
4. **Phase 4 — Post-processing**: Enable ILP solver, tune weights. Enable TTA.

### Training Config
```
epochs: 50-100
lr: 1e-4 (AdamW)
batch_size: 8 (for 12GB VRAM) or 16 (for 24GB)
unet_layers: 32,64,128
downsample: 1,4,4
window_size: 2
gradient_clip_norm: 1.0
best_model_metric: accuracy × recall
```

## Inference Pipeline (Kaggle Notebook)

```python
# 1. Load pretrained weights
model = UNetNodeTransformer.from_config(config)
model.load_state_dict(torch.load(weights_path))

# 2. For each test dataset
for dataset_dir in test_datasets:
    ds = open_dataset(dataset_dir, normalize=True)
    
    # 3. Sliding-window detection + edge prediction
    graph = predict(model, ds, config)
    
    # 4. ILP post-processing (if time allows)
    if use_ilp:
        graph = ilp_solve(graph, weights)
    
    # 5. Save GEFF
    save_graph(graph, output_path)

# 6. Convert to submission CSV
geffs_to_csv(pred_dir, output_csv)
```

### Runtime Budget (12h)
- Model loading: ~30s
- Per-dataset inference: ~2-5 min (detection + linking)
- ILP solving: ~1-10 min per dataset (dataset-size dependent)
- CSV conversion: negligible
- **Estimated total**: 1-3 hours for typical test set. Well within 12h limit.
- **Fallback**: If ILP is too slow, use greedy assignment (already implemented)

## Submission Format

```csv
dataset,row_type,node_id,t,z,y,x,source_id,target_id
ds_name,node,0,5,100,200,300,,,
ds_name,node,1,5,100,210,310,,,
ds_name,edge,,,,,,0,1
```

- `dataset` column must match test set folder names
- Nodes: `row_type=node, node_id, t, z, y, x`
- Edges: `row_type=edge, source_id, target_id`
- Generated by `geffs_to_csv.py` from predicted GEFF files

## Project Structure

```
biohub-cell-tracking/
├── data/                        # symlink to downloaded competition data
│   ├── train/                   # training zarr + geff files
│   └── test/                    # test zarr files (no labels)
├── src/
│   └── tracking_cellmot/        # forked from royerlab baseline
│       ├── models/
│       │   ├── temporal_unet.py       # TemporalUNet3D
│       │   └── simple_node_transformer.py  # SimpleNodeTransformer
│       ├── io.py                # dataset loading (Zarr + GEFF)
│       ├── img_proc.py          # image processing utilities
│       ├── metrics.py           # edge Jaccard evaluation
│       └── division_metrics.py  # division Jaccard evaluation
├── scripts/
│   ├── train_unet_transformer.py    # training script
│   ├── predict_unet_transformer.py  # inference script
│   ├── evaluate.py                  # local evaluation
│   ├── geffs_to_csv.py              # GEFF → submission CSV
│   ├── csv_to_geffs.py              # CSV → GEFF (validation)
│   ├── augmentations.py             # data augmentation
│   └── dataspec.py                  # data specification
├── notebooks/
│   └── submission.ipynb         # Kaggle submission notebook
├── configs/
│   └── best_hparams.json       # tuned hyperparameters
├── weights/                     # trained model checkpoints
├── predictions/                 # predicted GEFF files
├── pyproject.toml
└── README.md
```

## Dependencies

- Python >=3.11
- torch >=2.9.1
- tracksdata (royerlab/tracksdata)
- zarr >=3.0.10
- scipy
- tqdm
- uv (package manager)

## Risks & Mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| Data too large for local disk | Can't train | Download only training subset; use chunked zarr loading |
| ILP solver too slow on test set | Timeout on Kaggle | Fallback to greedy assignment; profile ILP locally first |
| Node over-prediction penalty | Score reduction | Tune detection threshold; monitor T_pred/T_true ratio |
| Sparse GT causes overfitting | Poor generalization | Use baseline's masked loss (only backprop on annotated edges) |
| VRAM overflow with large volumes | Training crash | Reduce batch_size; increase downsample factor |
| Submission CSV format errors | Invalid submission | Validate locally with csv_to_geffs.py round-trip |

## Success Criteria

1. Valid submission on leaderboard (no format errors)
2. Edge Jaccard > baseline score
3. Top 20% placement on public leaderboard
4. Division Jaccard > 0 (detecting at least some divisions)
