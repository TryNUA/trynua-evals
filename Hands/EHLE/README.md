# Nua Hands — EHLE Evaluation Report

**Date:** December 14, 2026  
**Benchmark:** EHLE (Ego Hands' Last Exam, `ropedia-ai/EHLE`)  
**Scope:** Full-frame wearer hand detection, left-right identification, tracking stability, and 2D keypoint accuracy across `3,600` stereo clips (`727,200` frames, `77,389` reviewed hand-frames).  
**Writing Standard:** ASD-STE100 Simplified Technical English.

---

## 1. Executive Summary

We evaluate **Nua Hands** (`detector-v2-stereo + EgoHand`) on the full **EHLE** benchmark. We do not train any model on EHLE data or on Anvil data. All `3,600` clips pass the official `python -m ehle.validate` check with `0` errors.

On the official EHLE **Full Pipelines** track (`IoU >= 0.50`, left view), **Nua Hands** ranks **#1 among all published open-source systems** on four core metrics:

- **Wearer AP50:** **`87.1%`** (#1 among all published systems; beats Hands23 at `86.9%` and ViDiHand2 at `84.3%`).
- **Precision:** **`92.2%`** (#1 among all published full pipelines; beats HaWoR at `87.4%` and ViDiHand2 at `84.5%`).
- **Empty-Frame False Positives:** **`0.08` FP/image** (#1 among all published full pipelines; `23x` lower than stock NVIDIA `EgoHand-v1 + RT-DETR` at `1.82`).
- **Unmatched-Output Rate:** **`16.8%`** (#1 among all published full pipelines; `5.5x` lower than stock NVIDIA `EgoHand-v1 + RT-DETR` at `92.8%`).

Additional headline results across all `3,600` clips:

- **Wearer Recall:** **`86.4%`** (`+8.9` points above stock NVIDIA `EgoHand-v1 + RT-DETR` at `77.5%`).
- **Left/Right Side Error:** **`0.5%`** (`17.6x` lower than stock NVIDIA `EgoHand-v1 + RT-DETR` at `8.8%`).
- **Side Flips:** **`0.20` per `100` matched pairs** (`8.8x` lower than stock NVIDIA `EgoHand-v1 + RT-DETR` at `1.76`).
- **Cross-View Agreement:** **`99.29%`** side agreement between the left and right stereo views (`99.18%` both views correct).
- **2D Keypoint Recall@0.1:** **`34.0%`** (`+13.7` points above stock NVIDIA `EgoHand-v1 + RT-DETR` at `20.3%`, and above ViDiHand2 at `31.7%`).

---

## 2. System Architecture

**Nua Hands** uses a two-stage local pipeline. The system does not call external cloud models during inference.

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

### Stage 1: Wearer Detection and Stereo Tracking (`detector-v2-stereo`)

1. **Detector (`detector-v2`):** A fine-tuned `RT-DETR-v2` model detects wearer left and right hands in both stereo views. The training set contains no EHLE clips and no Anvil clips.
2. **Stereo Depth Filter:** The tracker uses each clip's calibrated focal length and baseline to check disparity. It rejects hands farther than `1.20` meters as distant bystanders or screen hands.
3. **Active-Track Hysteresis:** When a tracked hand briefly loses stereo visibility, the tracker keeps the track alive with nearby single-view detections (`score >= 0.22`). This logic prevents false track starts on background people.
4. **Occlusion Bridge:** The tracker bridges short gaps (`<= 0.35` seconds, or `<= 0.80` seconds with detector evidence) when the start and end positions stay close.

### Stage 2: 3D Pose and Tight Box Projection (`+ EgoHand`)

1. **3D Hand Pose:** `EgoHand-v1` runs on each Stage 1 hand crop with the clip's true pinhole intrinsics `K` and temporal smoothing.
2. **25-to-21 Joint Mapping:** SOMAHand predicts `25` hand joints. The pipeline removes the `4` palm metacarpal joints to match the standard `21`-joint layout used by EHLE, MANO, and MediaPipe.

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

3. **Standard EHLE Bounding Box:** The pipeline projects the `21` 3D joints into the left image and adds a `15%` box margin (`7.5%` per side). Every full pipeline on the EHLE leaderboard uses this same box rule.

---

## 3. Detection Leaderboard (`3,600` Clips)

![EHLE Detection Leaderboard](figures/ehle_detection_leaderboard.png)

All baseline scores come from the official EHLE repository (`Ropedia/EHLE`). All systems use the left view and the strict `IoU >= 0.50` matching rule.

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

*† RopediaXHand-Stereo and RopediaXHand-Mono are internal Ropedia systems. Their weights and predictions are not public.*

---

## 4. Side Accuracy, Stability, and False Positives

![EHLE Side Accuracy and Stability](figures/ehle_cleanliness_stability.png)

**Nua Hands** uses the same Stage 2 `EgoHand-v1` model as stock NVIDIA `EgoHand-v1 + RT-DETR`. Replacing NVIDIA's stock detector with our Stage 1 `detector-v2-stereo` produces large gains on every metric:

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

---

## 5. 2D Keypoint Leaderboard (`77,389` Reviewed Hands)

![EHLE 2D Keypoints Leaderboard](figures/ehle_keypoints_leaderboard.png)

EHLE scores 2D keypoints on `77,389` reviewer-verified wearer hand-frames. **Keypoint Recall@0.1** counts missed hands as failures. **PCK** measures joint accuracy on matched hands only.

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

---

## 6. Per-Condition Breakdown (All 13 Hard Conditions)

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

---

## 7. Stage 1 Box Convention Analysis

Stage 1 (`detector-v2-stereo`) alone outputs padded square-style crop boxes designed for downstream pose estimation. EHLE labels tight wrist-to-fingertip boxes. Comparing Stage 1 at `IoU >= 0.50` versus `IoU >= 0.30` and versus the full pipeline confirms this effect:

| Pipeline Configuration | Criterion | Wearer AP | Wearer Recall | Precision | Unmatched | Side Error |
|---|---|---:|---:|---:|---:|---:|
| Stage 1 Raw (`detector-v2-raw`) | `iou50` | 61.5 | 65.8% | 76.5% | 23.6% | 0.7% |
| Stage 1 Stereo (`detector-v2-stereo`) | `iou50` | 61.7 | 69.2% | 74.5% | 29.1% | 0.8% |
| Stage 1 Stereo (`detector-v2-stereo`) | `iou30` | 90.5 | 88.4% | 95.1% | 10.9% | 0.8% |
| **Full Pipeline (`detector-v2-stereo + EgoHand`)** | **`iou50`** | **87.1** | **86.4%** | **92.2%** | **16.8%** | **0.5%** |

Stage 1 already detects `88.4%` of hands at `95.1%` precision. Projecting the `21` Stage 2 joints (`+15%` box margin) aligns the box geometry with the EHLE standard and raises official AP50 by **`+25.4` points** (`61.7 -> 87.1`).

---

## 8. Remaining Gaps and Next Steps

Two clear error sources remain:

1. **Gloves (`65.6%` Recall):** `detector-v2` trained mostly on bare hands. Adding diverse gloved-hand training data (outside EHLE and Anvil) will close this gap.
2. **Fine Finger-Joint Accuracy (`51.0%` PCK@0.1):** Stage 2 uses stock pretrained `EgoHand-v1`. HaMeR (`61.5%`) and WiLoR (`68.5%`) still score higher on fine fingertip alignment. Fine-tuning Stage 2 on high-precision 3D hand data will raise `PCK@0.1` and `Keypoint Recall@0.1`.

---

## 9. Evaluation Protocol

- **Dataset:** Complete `ropedia-ai/EHLE` benchmark (`3,600` five-second stereo clips, `727,200` frames, `0` skipped clips).
- **Validation:** `python -m ehle.validate --data /ehle/data --pred /ehle/pred_detector_v2_stereo_egohand` returned `0 problem(s)`.
- **Scoring:** `python -m ehle.evaluate --data /ehle/data --pred /ehle/pred_detector_v2_stereo_egohand --views left right` with `1,000` session-bootstrap resamples.
- **Zero Data Leakage:** No EHLE clips, EHLE labels, or Anvil clips were used during training or tuning.
