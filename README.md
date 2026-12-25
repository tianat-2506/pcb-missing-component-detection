# Reference-guided missing component detection on PCBs

**Phan Hoang Thien** · Collaborative computer vision research · 2026

A detector can miss a capacitor because of glare, a change in camera angle, or an actual removal. How can an inspection system tell these cases apart?

We start with a photograph of a correctly assembled printed circuit board (PCB). It tells us where each part belongs. We then check every expected position in the inspection image, including positions where the detector found nothing.

On a **four-board development set**, the system counted the missing parts correctly in **249 of 251 removal images with known counts (99.20%)**. Both errors were overcounts by one.

![Paired SMARTBIN image crops showing two capacitors, a connector and a potentiometer in the reference, with the corresponding inspection regions outlined in red.](figures/smartbin-comparison.png)

*An example beyond the four-board benchmark.* We added SMARTBIN using one annotated reference with 133 positions and no retraining. The system flagged four positions in one inspection image. The red boxes show predictions awaiting independent verification. This example is excluded from all benchmark results below.

## How the inspection works

![Reference retrieval and alignment establish the expected locations. Detection and classification supply evidence of visible parts. Both feed the same position-by-position inspection.](figures/workflow.svg)

1. **Find the board.** We rank reference images using Qwen2.5-VL visual features across four orientations. The highest-ranked image identified the right board in only 188 of 371 cases. Verifying the spatial layout with SIFT keypoints and a RANSAC homography raised that result to 371 of 371.
2. **Locate visible parts.** RT-DETR scans the full image, the board region and overlapping tiles. We merge duplicate proposals and classify each crop using a 19-class head trained on frozen visual features.
3. **Check the expected positions.** We project the reference positions into the inspection image. One-to-one matching prevents a single detection from accounting for two neighboring parts. At each position, we compare local appearance with intact views and allow small shifts caused by perspective. We flag suspected removals and mark poorly visible positions for review.

## What the benchmark measures

The 371 photographs show repeated views of four physical boards. Of the 291 images with removals, 251 have a recorded missing-part count. We included the other 40 in the alarm evaluation and excluded them from count comparisons.

| Board | Images | Intact | With removals | Exact counts / known removal counts |
| --- | ---: | ---: | ---: | ---: |
| RF4Relay | 140 | 20 | 120 | 100 / 100 |
| NPN8 | 90 | 20 | 70 | 59 / 60 |
| CNCV3 | 70 | 20 | 50 | 49 / 50 |
| TB6560 | 71 | 20 | 51 | 41 / 41 |
| **Total** | **371** | **80** | **291** | **249 / 251** |

**Image-level alarms.** The final run (Stage 37AB) raised at least one alert on all 291 removal images and none on the 80 intact images. An alarm establishes that the system flagged something. It can still identify the wrong position.

**Position-level checks.** On 321 images with provisional position labels, we matched predictions to reference position IDs within each image. We counted 2,581 matched flags, one extra flag and zero missed labels. The other 50 images were excluded from this check. This measures agreement with draft annotations, separate from detector mAP.

## What changed across iterations

![Exact counts on the same 251 images increased from 63 to 134, 208, 246, 246 and 249 across Stages 32 to 37AB. Mean absolute count error fell from 4.291 to 0.008.](figures/count-results.svg)

The board-level alarm results were already the same at Stage 32. Counting exposed errors that the alarm metric hid. A planar alignment can line up a connector's pins while its raised housing appears shifted. Local alignment and comparisons across intact views helped reduce these extra flags. Later iterations corrected the reference inventory and added checks specific to individual boards.

### One remaining error on CNCV3

![The same reference board with 13 sites flagged by Stage 36 and nine by Stage 37AB. Eight match provisional labels. P022 remains an extra flag.](figures/cncv3-review.png)

*Both panels show the same intact reference.* We plotted the recorded predictions for inspection image 63 on that reference so the expected parts remain visible. The thick outlines identify the positions flagged by each version.

Stage 36 flagged 13 positions for eight recorded removals. Checking connectors against two intact views cleared four extra flags. Stage 37AB retained all eight labeled positions and still flagged **P022**. The other count error occurred on NPN8, where the system reported five removals instead of four. That image lacks position labels, so the count alone cannot establish which flag was extra.

## Research scope

**My contribution.** I evaluated detector proposals, reference retrieval and alignment, investigated duplicate detections and classification errors, and compared successive versions against the same inspection cases.

**Limits.** We used these images to refine the system, including rules for specific positions. Multiple views can show the same removal event. The results describe development performance on these boards. Measuring transfer to new hardware requires independently annotated boards and capture sessions held out throughout development.
