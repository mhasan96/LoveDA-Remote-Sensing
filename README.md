<div align="center">

# Trustworthy Remote Sensing for Land-Cover Mapping
### Resolution-Aware Segmentation and Confidence Calibration on LoveDA

**Mehedi Hasan**

**SegFormer-B2 · Seven land-cover classes · 1,669 validation images**

[Results](#validation-results) · [Class analysis](#class-wise-validation-iou) · [Experiment scope](#what-the-experiments-establish) · [Code availability](#code-availability)

</div>

![Validation mIoU comparison for resized and tiled inference](assets/inference-comparison.png)

## Overview

This project studies how training, spatial resolution, inference strategy, and confidence calibration affect urban and rural land-cover segmentation. The pipeline uses **SegFormer-B2**, weighted cross-entropy plus Dice training, and overlapping tiled inference on the LoveDA dataset.

**Research status:** ongoing experimental project. Further training and evaluation are in progress; see [code availability](#code-availability) for release plans.

## Approach

1. Validate image and mask loading, class handling, training, and evaluation with quick runs.
2. Fine-tune SegFormer-B2 using **512 × 512 crops**, augmentation, mixed precision, and checkpoint monitoring.
3. Evaluate confidence using temperature scaling, expected calibration error (ECE), negative log likelihood, and Brier score.
4. Compare resized inference with overlapping **512 × 512 tiles on native 1024 × 1024 images**.
5. Inspect results for each land-cover class alongside overall mIoU.

```mermaid
flowchart LR
    A[LoveDA imagery] --> B[512 x 512 training crops]
    B --> C[SegFormer-B2: weighted CE + Dice]
    C --> D[Retained checkpoint]
    D --> E[512 resized inference]
    D --> F[Native 1024 tiled inference]
    E --> G[Segmentation and calibration analysis]
    F --> H[Segmentation and class-wise analysis]
```

## Validation results

| Protocol | Validation images | mIoU (%) |
| --- | ---: | ---: |
| Entire images resized to 512 × 512 | 1,669 | 49.45 |
| Native 1024 × 1024 images; overlapping 512 × 512 tiles | 1,669 | **53.09** |

**Absolute improvement: 3.64 percentage points.** Both values refer to the retained trained checkpoint evaluated using different inference protocols. Additional continuation fine-tuning did not improve the checkpoint-selection score, so the original checkpoint was retained.

The two protocols use different pixel grids. This comparison demonstrates the effect of the overall inference protocol; it does not isolate the effects of resolution and overlap averaging. It is not evidence that additional fine-tuning improved the model.

These are validation results from this project, not test-set leaderboard scores or reproduced results from other methods.

## Class-wise validation IoU

| Class | 512 resized (%) | 1024 tiled (%) |
| --- | ---: | ---: |
| Background | 50.88 | 52.83 |
| Building | 48.21 | 58.06 |
| Road | 54.22 | 56.43 |
| Water | 68.49 | 72.22 |
| Barren | 27.33 | 34.48 |
| Forest | 38.40 | 43.59 |
| Agriculture | **58.60** | 54.01 |

![Class-wise IoU for resized and tiled validation inference](assets/class-results.png)

Tiled inference improves IoU for six classes, while Agriculture decreases. The charts show the recorded validation metrics.

## Calibration

Temperature scaling reduced ECE from **11.21% to 2.85% under the 512 × 512 resized protocol**. These calibration measurements do not transfer automatically to the final tiled protocol. Temperature scaling changes confidence estimates without changing the per-pixel argmax labels.

## What the experiments establish

- Full training was completed for B2 with weighted CE + Dice. Short B0/CE and B2/CE runs checked that the pipeline worked; they are not full-training baseline comparisons.
- Preserving native-resolution detail through tiled inference improved the reported validation mIoU for the retained checkpoint.
- Further training did not improve the checkpoint-selection score.
- Calibration and segmentation accuracy answer different questions; tiled-protocol calibration remains to be evaluated.
- Urban-to-rural and rural-to-urban transfer still need separate experiments with fixed training and evaluation protocols.

## Next evaluation steps

Complete the full B2 cross-entropy baseline; compare resized, non-overlapping, and overlapping inference at a common output grid; inspect Agriculture confusion; and measure calibration under the final tiled protocol. 

## Repository contents

| Path | Contents |
| --- | --- |
| `assets/` | Charts of recorded validation metrics and figure provenance |
| `results/inference.csv` | Overall inference comparison |
| `results/class-iou.csv` | Class-wise validation IoU |

## Code availability

**Code will be available upon acceptance of the associated paper.** The project is currently under development.

## Resources

- [LoveDA dataset and benchmark](https://github.com/Junjue-Wang/LoveDA)
- [SegFormer](https://github.com/NVlabs/SegFormer)

LoveDA and SegFormer are third-party resources credited to their original authors. Access and use remain subject to their respective terms.

[Research profile](https://github.com/mhasan96) · [Website](https://sites.google.com/view/i-am-mehedi) · [Contact](mailto:hasanme1@msu.edu)
