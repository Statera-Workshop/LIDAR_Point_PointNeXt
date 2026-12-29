# LIDAR_Point_PointNeXt

**PAI-SG Phase 11 `PointNeXt` - first-pass (S) check passed: it runs and does better than a simple reference on simple data**

> Trained on KITTI Object (CC BY-NC-SA 3.0): **the released weights are for non-commercial use only**; the data are not included.

Part of the Physical AI Spider Grid (PAI-SG) of the Statera Working Group. **S level**: one fixed setting, no tuning, judged on seed 777, small controlled data. It is not a benchmark and not evidence for a robot, a Jetson or a driving stack.

## Status

| item | function (Taxonomy) | learning paradigm | evidence_level | S verdict (seed 777) | value (seed 777) | seeds passed |
|---|---|---|---|---|---|---|
| PointNeXt | `perception.observed_attribute` | supervised | from_scratch, S budget | pass | 0.921 | 5 / 5 |

## Method

Set abstraction with normalised offsets, inverted residual MLP blocks.

This is a **light re-implementation of the core idea** written for this check (small network, short schedule), not the authors' code and not a reproduction of the paper's numbers.

Paper: Qian et al., PointNeXt: Revisiting PointNet++ with improved training and scaling strategies, NeurIPS 2022

## Results

Data: KITTI Object, first 3,000 training frames: 512-point object crops (Car, Pedestrian, Cyclist, background box); every 5th frame is test.

Value: class-balanced accuracy over 4 classes (chance 0.25; minimum 0.35).

| seed | run | value | reference | minimum | loss first 10 % -> last 10 % | S verdict |
|---|---|---|---|---|---|---|
| 777 | `li_pointnext` | 0.921 | 0.250 | 0.350 | 0.547 -> 0.382 | pass |
| 778 | `li_pointnext_s778` | 0.933 | 0.250 | 0.350 | 0.547 -> 0.384 | pass |
| 779 | `li_pointnext_s779` | 0.929 | 0.250 | 0.350 | 0.553 -> 0.380 | pass |
| 780 | `li_pointnext_s780` | 0.920 | 0.250 | 0.350 | 0.553 -> 0.380 | pass |
| 781 | `li_pointnext_s781` | 0.925 | 0.250 | 0.350 | 0.554 -> 0.382 | pass |

All 5 finished seeds: mean 0.926, range 0.920 - 0.933 (failed runs included).

![training loss](curve.png)

<details><summary>Details of the seed-777 run</summary>

| key | value |
|---|---|
| params | 1092772 |
| n_train | 10714 |
| n_test | 2765 |
| frames | 3000 |
| class_counts | [8685, 1539, 508, 2747] |
| confusion | [[1737, 0, 2, 25], [1, 283, 30, 15], [2, 1, 115, 5], [36, 10, 7, 496]] |
| train_min | 5.0 |
| peak_vram_gb | 1.05 |

</details>

S rule: completed; mean training loss of the last 10 % of the steps <= 0.8 x the first 10 %; value >= minimum. All limits were fixed before the runs.

## Weights

Release v1.0: `li_pointnext_model.pth` (4.4 MB), SHA-256 `b111916fa922491cd587c8190ea99aa815e7a7abd9217072a2c25c880dfcf0ca`.

## Reproduce

```bash
export P2_ROOT=$PWD/work && mkdir -p $P2_ROOT/datasets   # put the data named above in $P2_ROOT/datasets
cd code
P2_SEED=777 python p11_lidar.py --model pointnext --name li_pointnext
python s_table.py
```

Environment: RTX 4070 Laptop 8 GB, Ubuntu, PyTorch 2.5.1 + CUDA 12.4. Code license: MIT.
