# Nua Hands — EHLE Evaluation Report

**Date:** December 14, 2026  
**Benchmark:** EHLE (Ego Hands' Last Exam, `ropedia-ai/EHLE`)  
**Scope:** Full-frame wearer hand detection, left-right identification, tracking stability, and 2D keypoint accuracy across `3,600` stereo clips (`727,200` frames, `77,389` reviewed hand-frames).  
**Protocol:** Official `Ropedia/EHLE` evaluator (`python -m ehle.validate` returned `0` errors; `python -m ehle.evaluate --views left right`).

---

## 1. Executive Summary

We evaluate **Nua Hands** (`detector-v2-stereo + EgoHand`) on the complete **EHLE** benchmark. We do not train on any EHLE data.

On the official EHLE **Full Pipelines** track (`IoU >= 0.50`, left view), **Nua Hands** ranks **#1 among all published open-source systems** on four primary metrics:

- **Wearer AP50:** **`87.1%`** (#1 among all published systems; ahead of Hands23 at `86.9%` and ViDiHand2 at `84.3%`).
- **Precision:** **`92.2%`** (#1 among all published full pipelines; ahead of HaWoR at `87.4%` and ViDiHand2 at `84.5%`).
- **Empty-Frame False Positives:** **`0.08` FP/image** (#1 among all published full pipelines; `23x` lower than stock NVIDIA `EgoHand-v1 + RT-DETR` at `1.82`).
- **Unmatched-Output Rate:** **`16.8%`** (#1 among all published full pipelines; `5.5x` lower than stock NVIDIA `EgoHand-v1 + RT-DETR` at `92.8%`).

Additional results across all `3,600` clips:

- **Wearer Recall:** **`86.4%`** (`+8.9` points above stock NVIDIA `EgoHand-v1 + RT-DETR` at `77.5%`).
- **Left/Right Side Error:** **`0.5%`** (`17.6x` lower than stock NVIDIA `EgoHand-v1 + RT-DETR` at `8.8%`).
- **Side Flips:** **`0.20` per `100` matched pairs** (`8.8x` lower than stock NVIDIA `EgoHand-v1 + RT-DETR` at `1.76`).
- **Cross-View Agreement:** **`99.29%`** left-right side agreement across the stereo pair (`99.18%` both views correct).
- **2D Keypoint Recall@0.1:** **`34.0%`** (`+13.7` points above stock NVIDIA `EgoHand-v1 + RT-DETR` at `20.3%`, and above ViDiHand2 at `31.7%`).

---

## 2. How to Read EHLE Metrics

EHLE tests whether a hand-tracking system finds only the camera wearer's hands, keeps left and right labels stable, and places accurate 2D skeletons during difficult real-world activity.

- **Wearer AP50 (Higher is better):** Measures overall detection and confidence ranking for the wearer's hands across all score thresholds. A predicted box counts as a match only when its overlap (`IoU`) with the tight ground-truth hand box is `0.50` or higher.
- **Wearer Recall (Higher is better):** The share of real wearer hands that the system detects at its fixed operating threshold. High recall means fewer missing hands and fewer tracking gaps.
- **Precision (Higher is better):** The share of predicted hands that match a real wearer hand. High precision means fewer false boxes on background objects or other people.
- **FP/img on Empty Frames (Lower is better):** Average false detections per frame when no hands appear in the image. A low value shows the model does not hallucinate hands on empty scenes.
- **Unmatched-Output Rate (Lower is better):** The share of all predicted boxes that do not match any ground-truth hand.
- **Side Error and Side Flips / 100 (Lower is better):** Side Error is the share of matched hands assigned the wrong left or right label. Side Flips measures how often a tracked hand switches between left and right across consecutive frames.
- **Keypoint Recall@0.1 and PCK (Higher is better):** `PCK@0.1` is the share of `21` hand joints placed within `10%` of the hand's size on matched hands. `Keypoint Recall@0.1` scores all `77,389` reference hands and counts missed hands as zero, so it reflects both detection coverage and joint accuracy together.

---

## 3. System Overview

**Nua Hands** uses a two-stage local stereo pipeline:

```mermaid
flowchart LR
    L["Left Stereo Video"] --> D["Stage 1: Nua detector-v2 (RT-DETR-v2)"]
    R["Right Stereo Video"] --> D
    D --> S["Stereo Filter: Arm-Reach Depth (0.05m-1.20m) + Bystander Veto"]
    S --> H["Active-Track Hysteresis + Occlusion Bridge"]
    H --> E["Stage 2: EgoHand-v1 (3D SOMA-X Pose, True Pinhole K)"]
    E --> P["Project 25 SOMA Joints -> Slice 21 Standard Joints"]
    P --> O["Output: 21 Keypoints + Tight Box (+15% Margin)"]
```

1. **Stage 1 (`detector-v2-stereo`):** Detects wearer hands in both stereo views, rejects distant bystanders by stereo depth, and maintains active hand tracks through brief occlusion.
2. **Stage 2 (`+ EgoHand`):** Estimates 3D hand pose on each hand crop, slices the `25` SOMA joints to the standard `21`-joint layout (omitting the `4` palm metacarpals), and outputs the `21` projected joints with the standard EHLE `+15%` bounding box.

```mermaid
flowchart TD
    A["SOMAHand 25 Joints"] --> B["Keep Index 0: Wrist (1)"]
    A --> C["Keep Indices 1-4: Thumb (4)"]
    A --> D["Drop Palm Metacarpals: Indices 5, 10, 15, 20"]
    A --> E["Keep Fingers: Index 6-9, Middle 11-14, Ring 16-19, Little 21-24 (16)"]
    B --> F["Standard 21-Joint Output (EHLE Format)"]
    C --> F
    E --> F
```

---

## 4. Detection Leaderboard (`3,600` Clips)

![EHLE Detection Leaderboard](figures/ehle_detection_leaderboard.png)

All baseline scores come directly from the official EHLE repository (`Ropedia/EHLE`, left view, `IoU >= 0.50`).

| System | Track | Threshold | Wearer AP50 | Wearer Recall | Precision | FP/img (Empty) | Unmatched | Side Error | Flips / 100 |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| RopediaXHand-Stereo† | Full (stereo) | — | n/a | 92.5 | 97.9 | 0.01 | 5.2 | 0.3 | 0.07 |
| RopediaXHand-Mono† | Full | — | n/a | 90.4 | 96.2 | 0.02 | 8.3 | 0.4 | 0.18 |
| **Nua Hands (`detector-v2-stereo + EgoHand`)** | **Full (stereo)** | **0.50** | **87.1** | **86.4** | **92.2** | **0.08** | **16.8** | **0.5** | **0.20** |
| Hands23 | Detector | 0.70 | 86.9 | 86.8 | 80.3 | 0.18 | 29.2 | 7.4 | 3.61 |
| ViDiHand2 | Full | 0.05 | 84.3 | 88.2 | 84.5 | 0.17 | 32.7 | 0.3 | 0.18 |
| WiLoR detector | Detector | 0.30 | 77.2 | 79.3 | 75.2 | 0.16 | 34.7 | 5.1 | 3.16 |
| WiLoR | Full | 0.30 | 75.4 | 79.4 | 75.2 | 0.16 | 34.8 | 5.0 | 3.09 |
| HaMeR | Full | 0.50 | 72.0 | 86.1 | 64.1 | 0.37 | 56.9 | 3.3 | 2.91 |
| NVIDIA RT-DETR (raw) | Detector | 0.50 | 71.9 | 72.0 | 77.1 | 0.24 | 37.2 | 22.4 | 8.84 |
| EgoHand-v1 + RT-DETR (stock NVIDIA) | Full | — | n/a | 77.5 | 59.1 | 1.82 | 92.8 | 8.8 | 1.76 |
| HaWoR | Full | — | n/a | 75.5 | 87.4 | 0.21 | 23.1 | 2.3 | 0.54 |
| MINT | Full | 0.50 | 67.1 | 74.4 | 72.3 | 0.24 | 44.9 | 0.5 | 0.29 |
| ACE-Ego-Hand | Full | 0.50 | 44.1 | 64.2 | 64.4 | 0.10 | 45.2 | 0.6 | 0.28 |
| MediaPipe Hands | Detector | — | n/a | 45.7 | 96.3 | 0.01 | 3.0 | 14.4 | 8.40 |
| InterFormer (EgoHOS) | Detector | 0.00 | 3.1 | 15.2 | 13.4 | 0.25 | 84.9 | 3.3 | 0.75 |

*† RopediaXHand-Stereo and RopediaXHand-Mono are unreleased internal Ropedia systems.*

**What this result shows:** Most open-source detectors trade precision for recall. For example, HaMeR reaches `86.1%` recall but drops to `64.1%` precision with `56.9%` unmatched outputs. **Nua Hands** achieves both high recall (`86.4%`) and high precision (`92.2%`) at the same time, while keeping empty-frame false positives at `0.08` per image.

---

## 5. Side Accuracy, Stability, and Gain Over Stock EgoHand-v1

![EHLE Side Accuracy and Stability](figures/ehle_cleanliness_stability.png)

**Nua Hands** uses the same Stage 2 `EgoHand-v1` pose model as the published `EgoHand-v1 + RT-DETR` baseline. Comparing the two rows directly isolates the gain from Nua's Stage 1 detector and stereo tracker:

| Metric | Stock NVIDIA `EgoHand-v1 + RT-DETR` | Nua Hands (`detector-v2-stereo + EgoHand`) | Change |
|---|---:|---:|---:|
| Wearer Recall | 77.5% | **86.4%** | **+8.9 pts** |
| Precision | 59.1% | **92.2%** | **+33.1 pts** |
| Empty-Frame FP / Image | 1.82 | **0.08** | **22.8x lower** |
| Unmatched-Output Rate | 92.8% | **16.8%** | **5.5x lower** |
| Left/Right Side Error | 8.8% | **0.5%** | **17.6x lower** |
| Side Flips / 100 | 1.76 | **0.20** | **8.8x lower** |
| 2D Keypoint Recall@0.1 | 20.3% | **34.0%** | **+13.7 pts** |
| 2D PCK@0.1 (Matched Hands) | 40.8% | **51.0%** | **+10.2 pts** |

Cleaner Stage 1 crops and lower left-right confusion (`0.5%` vs. `8.8%`) directly improve Stage 2 skeleton accuracy by `+10.2` points in `PCK@0.1` and `+13.7` points in `Keypoint Recall@0.1`, with zero changes to the pose weights.

---

## 6. 2D Keypoint Leaderboard (`77,389` Reviewed Hands)

![EHLE 2D Keypoints Leaderboard](figures/ehle_keypoints_leaderboard.png)

| System | Keypoint Recall@0.1 | Coverage | PCK@0.05 | PCK@0.1 | PCK@0.2 |
|---|---:|---:|---:|---:|---:|
| HaMeR | 43.2 | 70.2 | 34.4 | 61.5 | 81.8 |
| RTMW whole-body | 36.1 | 67.9 | 31.4 | 53.2 | 74.9 |
| WiLoR | 36.0 | 52.6 | 38.1 | 68.5 | 88.7 |
| **Nua Hands (`detector-v2-stereo + EgoHand`)** | **34.0** | **66.6** | **24.2** | **51.0** | **76.5** |
| WiLoR detector | 32.0 | 52.5 | 31.1 | 60.8 | 83.8 |
| ViDiHand2 | 31.7 | 82.3 | 15.4 | 38.5 | 67.0 |
| EgoHand-v1 + RT-DETR (stock NVIDIA) | 20.3 | 49.8 | 17.4 | 40.8 | 67.3 |
| HaWoR | 18.3 | 43.3 | 14.7 | 42.4 | 76.6 |
| MediaPipe Hands | 14.1 | 21.7 | 35.9 | 64.9 | 85.9 |
| ACE-Ego-Hand | 13.5 | 69.5 | 5.5 | 19.5 | 52.7 |
| MINT | 13.4 | 64.0 | 6.2 | 21.0 | 50.9 |

**What this result shows:** Because `Keypoint Recall@0.1` combines detection coverage and joint precision, **Nua Hands (`34.0%`)** outperforms ViDiHand2 (`31.7%`) and WiLoR detector (`32.0%`), and ranks just behind WiLoR (`36.0%`) and RTMW (`36.1%`). On coarse-to-medium joint alignment (`PCK@0.2 = 76.5%`), Nua Hands matches HaWoR (`76.6%`) and exceeds ViDiHand2 (`67.0%`) and RTMW (`74.9%`).

---

## 7. Per-Condition Performance (All 13 Hard Conditions)

![EHLE Per-Condition Breakdown](figures/ehle_conditions_breakdown.png)

### Presence and Ownership

| System | No Hands FP/img | 1-Hand Recall | 1-Hand Side Err | Bystander Owner Acc | Others as Wearer | Bystander AP50 | Bystander Recall | Distractor False/img |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Stage 1 Only (`detector-v2-stereo`) | **0.02** | 67.6% | 1.4% | 92.1% | **9.7%** | 64.9 | 68.9% | **0.09** |
| **Full Pipeline (`+ EgoHand`)** | 0.03 | **88.0%** | **0.8%** | **93.0%** | 9.8% | **79.3** | **78.2%** | 0.10 |

### Interaction and Visibility

| System | Crossing Side Err | Crossing Flips/100 | Overlap Recall | Overlap Dropouts/track | Hand-Object Recall | Partly Hidden Recall | Frame Boundary Recall | Small Hands AP50 | Small Hands Recall |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Stage 1 Only (`detector-v2-stereo`) | 2.1% | 0.86 | 70.0% | 3.17 | 66.1% | 63.4% | 68.9% | 46.9 | 62.5% |
| **Full Pipeline (`+ EgoHand`)** | **1.0%** | **0.44** | **86.1%** | **1.27** | **88.5%** | **86.7%** | **87.4%** | **75.5** | **79.4%** |

### Appearance and Motion

| System | Gloves Recall | Gloves Side Err | Low-Quality Recall | Low-Light Recall | Overexposed Recall | Low-Res Recall† | Walking Recall | Fast-Motion Recall | Motion-Blur Recall† |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Stage 1 Only (`detector-v2-stereo`) | 62.9% | 0.8% | 73.0% | 68.6% | 79.2% | 58.8% | 66.8% | 71.0% | 66.4% |
| **Full Pipeline (`+ EgoHand`)** | **65.6%** | **0.6%** | **90.6%** | **86.3%** | **97.2%** | **70.9%** | **87.0%** | **85.9%** | **81.1%** |

*† Fewer than 30 sessions: reported, not ranked.*

**Key takeaways across conditions:**
- **Strongest conditions:** Overexposed video (`97.2%` recall), low-quality video (`90.6%`), hand-object occlusion (`88.5%`, `86.7%` when partly hidden), single-hand frames (`88.0%`), frame boundaries (`87.4%`), and walking (`87.0%`).
- **Ownership separation:** `93.0%` owner accuracy when another person's hands appear in frame, and `0.03` false positives per image on empty windows.
- **Hardest conditions:** Gloved hands (`65.6%` recall) and small distant hands (`79.4%` recall), though left-right side error remains below `1%` (`0.6%` on gloves).
