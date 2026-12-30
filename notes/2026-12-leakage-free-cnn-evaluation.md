# Fixing Threshold & Aggregation Leakage in Small-Sample CNNs

- **Date:** 2026-12-30
- **Category:** Computer Vision
- **Source Repo:** [MahdiHbb1/fabric-defect-cnn-dual-branch-cnn](https://github.com/MahdiHbb1/fabric-defect-cnn-dual-branch-cnn)

## Problem

An early evaluation of my undergraduate thesis dual-branch CNN (VGG16 RGB + Sobel edge branch) on the AITEX fabric defect dataset showed around 85% accuracy. Auditing the pipeline revealed **threshold and aggregation leakage**: both the classification threshold and the patch-to-image aggregation rule were tuned on the same data used to report final accuracy.

## Protocol Redesign (v9)

To obtain honest, reproducible estimates, the pipeline was rebuilt as a strict nested evaluation:

1. **Dataset scale:** 247 source images (106 defect, 141 clean), extracted into 13,540 CLAHE-normalized `256x256` patches (`stride 64`, `min std 5.0`).
2. **Mask-aware labeling:** A patch is labeled defect only when the ground-truth defect mask covers more than `1%` of the patch area (386 positive patches, `2.85%` positive rate).
3. **Locked holdout before training:** 50 images (21 defect, 29 clean) are held out once via stratified split (`random_state=42`) and never used during training, aggregation choice, or threshold search.
4. **5-fold DEV CV (197 images):** Comparing aggregation rules under fixed `0.5` threshold chose `max`-pooling (mean F1 `0.689`) over `top3mean` (`0.677`) and `mean` (`0.557`). Each fold picked an F1-optimal validation threshold (`[0.396, 0.161, 0.254, 0.691, 0.277]`), giving a median locked-test threshold of `0.277`.
5. **Fair baselines:** Single-branch `VGG16+RGB` and `MobileNetV2+RGB` were retrained from scratch on the exact same persisted split keys and hyperparameters.

## Locked Test Results (50 Images)

| Model | Patch AUC | Patch PR-AUC | Patch MCC | Image Acc | Image F1 | Image AUC | Image PR-AUC | Image MCC |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Dual-Branch VGG16 RGB-Sobel (Proposed) | 0.925 | 0.188 | 0.237 | 70.0% | 0.701 | 0.793 | 0.764 | 0.428 |
| VGG16+RGB (Baseline) | 0.827 | 0.171 | 0.070 | 74.0% | 0.742 | 0.768 | 0.702 | 0.493 |
| MobileNetV2+RGB (Baseline) | 0.470 | 0.080 | 0.066 | 66.0% | 0.655 | 0.639 | 0.643 | 0.290 |

## Key Takeaway

Removing leakage reversed the headline accuracy claim: at `n=50` images (where 1 image equals `2%` accuracy), plain `VGG16+RGB` leads hard classification (`74.0%` vs `70.0%`), while the dual-branch RGB-Sobel model ranks defect likelihood better (`Patch AUC 0.925`, `Image AUC 0.793`, `Image PR-AUC 0.764`). Under a `2.85%` patch-level positive rate, reporting PR-AUC and MCC alongside AUC-ROC and locking the test set before any decision prevents overclaiming from small-sample noise.
