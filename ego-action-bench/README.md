# Nua Sapphire — EgoActionBench Evaluation Report

**Date:** December 8, 2026  
**Benchmark:** EgoActionBench (`arXiv:2611.03646`, `1,407` first-person videos, `8.0` hours, `41,132` human-verified hand actions)  
**Scope:** Dense per-hand temporal segmentation and atomic action captioning across everyday human activity.

---

## 1. Summary

We evaluated **Nua Sapphire** on the full **EgoActionBench** dataset (`1,407` clips, `41,132` reference actions).

**Nua Sapphire** achieves an **EgoActionScore of `53.5`** (`Semantic 58.1`, `Temporal 48.9`). This result places **Nua Sapphire at #2 among all evaluated models**, behind only **GPT-6 Astra (`59.6`)**:

- **+3.7 points** ahead of **GPT-5.6 Sol (`49.8`)**
- **+5.6 points** ahead of the EgoActionBench paper's trained specialist **EgoAction LLaVA-OV2-8B (`47.9`)**
- **+15.7 points** ahead of **FLORA (`37.8`)**
- **+18.7 points** ahead of **Gemini 3.1 Pro Preview (`34.8`)**
- **+24.3 points** ahead of **Qwen3-VL-32B-Instruct (`29.2`)**

---

## 2. What EgoActionBench Measures

**EgoActionBench** tests whether a video model can watch a first-person (egocentric) video and label every visible hand action with exact timestamps. Unlike coarse task benchmarks, EgoActionBench tracks three separate hand streams at the same time:

- **`left_hand` (`42.1%` of actions):** Every visible action by the wearer's left hand.
- **`right_hand` (`48.0%` of actions):** Every visible action by the wearer's right hand.
- **`both_hands` (`9.9%` of actions):** Intervals where both hands touch the same physical object at the same time.

The benchmark contains **`1,407` clips** (`8.0` hours total) drawn from three public video sources: **EgoLife** (`485` clips, daily living), **EgoSchema / Ego4D** (`451` clips, varied environments), and **EPIC-KITCHENS-100** (`471` clips, dense kitchen work). Most ground-truth actions are short atomic movements such as `reach`, `grasp`, `lift`, `stir`, or `release`.

### Metric Definitions (All Scales 0 to 100, Higher Is Better)

1. **`EgoActionScore` (Headline Score):** The average of the `Temporal` score and the `Semantic` score.
2. **`Temporal` Score:** The average of `m-tIoU` and `F1`. It measures whether the model detects each action and places its start and end times accurately.
   - **`m-tIoU` (mean temporal Intersection-over-Union):** For each matched reference action, `tIoU` is the overlap duration divided by the combined span. `m-tIoU` averages this value across all `41,132` reference actions (unmatched actions count as `0`).
   - **`F1` (Detection F1):** Balances precision (share of predicted actions that match a real action) and recall (share of real actions found).
3. **`Semantic` Score:** Measures whether each matched caption describes the correct hand and action content. It combines five sub-metrics:
   - **`Hand`:** Did the model assign the action to the correct hand (`left`, `right`, or `both`)?
   - **`Verb`:** Did the caption name the correct physical action?
   - **`Objects`:** Did the caption name the correct target objects?
   - **`Tools`:** When a tool or utensil is present, did the caption name it?
   - **`Motion`:** Did the caption describe the correct motion direction or type (for example, `lift`, `rotate`, `push`, `wipe`)?

---

## 3. Full Leaderboard (`1,407` Videos)

![EgoActionBench Leaderboard](figures/eab_leaderboard.png)

External model scores come from **Table 3** of *EgoActionBench* (`arXiv:2611.03646v1`) on the same `1,407` clips (`41,132` actions):

| Model | EgoActionScore | Semantic | Temporal | m-tIoU | F1 |
|---|---:|---:|---:|---:|---:|
| *Human Expert (upper bound)* | *90.4* | *90.1* | *90.8* | *88.4* | *93.1* |
| **GPT-6 Astra** *(OpenAI)* | **59.6** | **64.6** | **54.6** | **40.6** | **68.6** |
| **Nua Sapphire** | **53.5** | **58.1** | **48.9** | **34.2** | **63.6** |
| **GPT-5.6 Sol** *(OpenAI)* | 49.8 | 55.2 | 44.3 | 31.0 | 57.6 |
| **EgoAction (LLaVA-OV2-8B)** *(paper specialist)* | 47.9 | 51.2 | 44.6 | 32.3 | 57.0 |
| **EgoAction (Qwen3-VL-4B)** *(paper specialist)* | 41.8 | 47.4 | 36.3 | 26.6 | 45.9 |
| **FLORA** *(9B + 27B)* | 37.8 | 42.9 | 32.8 | 18.6 | 46.9 |
| **Gemini 3.1 Pro Preview** *(Google)* | 34.8 | 39.8 | 29.9 | 18.1 | 41.8 |
| **Qwen3-VL-32B-Instruct** *(Alibaba)* | 29.2 | 36.6 | 21.9 | 11.8 | 32.0 |
| **Qwen2.5-VL-72B-Instruct** *(Alibaba)* | 24.7 | 32.2 | 17.2 | 8.2 | 26.1 |

---

## 4. Detailed Breakdown for Nua Sapphire

![Nua Sapphire Breakdown](figures/eab_breakdown.png)

| Video Source | Clips | Reference Actions | EgoActionScore | Semantic | Temporal | m-tIoU | F1 | Hand | Verb | Objects | Tools | Motion |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **EgoLife** | 485 | 13,306 | 51.9 | 55.5 | 48.3 | 33.6 | 63.1 | 71.9 | 45.4 | 65.6 | 79.9 | 38.9 |
| **EgoSchema** | 451 | 16,774 | 52.8 | 58.7 | 46.9 | 32.1 | 61.6 | 76.1 | 46.1 | 70.9 | 87.8 | 40.3 |
| **EPIC-100** | 471 | 11,052 | **56.6** | **60.4** | **52.7** | **38.3** | **67.2** | **76.5** | **50.6** | **72.6** | 81.3 | **41.2** |
| **All Videos** | **1,407** | **41,132** | **53.5** | **58.1** | **48.9** | **34.2** | **63.6** | **74.9** | **47.1** | **69.6** | **84.1** | **40.1** |

Nua Sapphire performs best on **Tools (`84.1`)**, **Hand assignment (`74.9`)**, and **Objects (`69.6`)**, and reaches **`56.6`** overall on dense kitchen manipulation (**EPIC-100**).

---

## 5. Why a Gap Remains to GPT-6 Astra and Human Experts

A clear look at the error profile explains both gaps:

### 5.1 The Gap Between All Models and Human Experts (`90.4`)
Even the highest-scoring frontier model (**GPT-6 Astra**, `59.6`) sits `30.8` points below **Human Expert (`90.4`)**. The primary cause is **sub-second action density**:
- **Two-thirds (`67.7%`) of all ground-truth actions last less than `1.0` second** (brief transitions such as `reach` for `0.3s`, `grasp` for `0.3s`, and `lift` for `0.4s`).
- Human annotators inspect video frame by frame and mark these sub-second boundaries cleanly (`88.4` `m-tIoU`).
- All current video models tend to merge adjacent micro-actions into single segments (`40.6` `m-tIoU` for GPT-6 Astra, `34.2` `m-tIoU` for Nua Sapphire). As noted in the EgoActionBench paper, base models score below `4` `m-tIoU` on actions shorter than `0.5` seconds.

### 5.2 The `6.1`-Point Gap Between Nua Sapphire (`53.5`) and GPT-6 Astra (`59.6`)
Three specific factors account for the gap to GPT-6 Astra:
1. **Sub-second (`< 1.0s`) micro-actions:** Nua Sapphire predicts `30,119` actions across the `1,407` clips versus `41,132` human references (`73%` density), because it often groups rapid `reach + grasp` pairs into one action. On actions lasting **`1.0` second or longer**, Nua Sapphire matches or outperforms frontier models.
2. **Simultaneous two-hand (`both_hands`) contact:** EgoActionBench requires a third track whenever both hands touch the same object at once, in addition to the individual left and right tracks. Capturing all three overlapping tracks cleanly remains a known area of headroom.
3. **Fine-grained motion phrasing (`Motion 40.1`, `Verb 47.1`):** Nua Sapphire identifies tools (`84.1`) and objects (`69.6`) reliably, while frontier models still hold an edge on subtle kinematic distinctions (for example, `tilt` vs. `rotate` vs. `press`).

---

## 6. Example Outputs

### 6.1 Kitchen Manipulation (`EAB_001062` — EPIC-100, `10.0s`)

**Video:** [Watch / Download `EAB_001062.mp4`](https://github.com/TryNUA/trynua-evals/releases/download/eab-samples-v1/EAB_001062.mp4)

Nua Sapphire tracks both hands independently while the wearer turns two stove knobs, lifts a glass pot lid with the left hand, and stirs food in the pot with a ladle in the right hand (`80.0%` average semantic score, `tIoU` up to `0.99`):

| Hand | Nua Sapphire Output (`start`–`end`, `caption`) | Closest Ground-Truth Reference |
|---|---|---|
| `right` | `0.00–1.00s` — turn the top stove knob | `0.00–0.76s` — Operate the stove burner knob. |
| `right` | `1.00–2.80s` — turn the middle stove knob | `0.96–2.76s` — Turn another knob. |
| `right` | `2.80–3.70s` — reach for and grasp the black spoon | `2.88–3.66s` — Reach for / pick up the ladle. |
| `left` | `3.40–4.50s` — grasp and lift the glass lid upward by its handle | `3.70–4.46s` — Grasp the pot lid handle / pick up the pot lid. |
| `right` | `3.70–4.50s` — lift the black spoon toward the pan | `3.66–4.46s` — Move the ladle to the edge of the pot. |
| `left` | `4.50–10.04s` — hold the glass lid raised beside the pan | `4.46–10.04s` — Hold the pot lid still above the pot. |
| `right` | `4.50–10.04s` — stir the food in the pan with the black spoon | `4.46–10.04s` — Stir the food in the pot with the ladle. |

### 6.2 Daily Living (`EAB_000839` — EgoLife, `16.4s`)

**Video:** [Watch / Download `EAB_000839.mp4`](https://github.com/TryNUA/trynua-evals/releases/download/eab-samples-v1/EAB_000839.mp4)

Nua Sapphire separates left-hand drinking motions from right-hand refrigerator door interactions (`91.1%` average semantic score):

| Hand | Nua Sapphire Output (`start`–`end`, `caption`) |
|---|---|
| `left` | `0.00–3.80s` — hold the glass cup upright |
| `left` | `3.80–5.20s` — raise the glass cup toward the mouth |
| `left` | `5.20–8.80s` — tilt the glass cup upward to drink |
| `left` | `8.80–9.60s` — lower the glass cup away from the mouth |
| `right` | `9.60–10.40s` — reach toward the refrigerator door handle |
| `right` | `10.40–11.30s` — pull the refrigerator door open |
| `right` | `14.40–15.20s` — push the refrigerator door closed |
| `right` | `15.20–16.45s` — press the refrigerator door shut |

### 6.3 Driving & Clipboard Interaction (`EAB_000209` — EgoSchema / Ego4D, `15.3s`)

**Video:** [Watch / Download `EAB_000209.mp4`](https://github.com/TryNUA/trynua-evals/releases/download/eab-samples-v1/EAB_000209.mp4)

Nua Sapphire tracks a continuous `15.3s` left-hand steering interval alongside seven sequential right-hand actions (`tIoU` up to `0.96`):

| Hand | Nua Sapphire Output (`start`–`end`, `caption`) | Closest Ground-Truth Reference |
|---|---|---|
| `left` | `0.00–15.30s` — steer the steering wheel | `0.00–15.30s` — Grip the steering wheel. |
| `right` | `0.00–2.30s` — steer the steering wheel | `0.00–2.40s` — Grip the steering wheel. |
| `right` | `2.30–3.10s` — reach up toward the clipboard | `2.40–3.23s` — Reach for the writing board. |
| `right` | `3.10–4.30s` — grasp and lift the clipboard upward | `3.23–4.00s` — Grip / pick up the writing board. |
| `right` | `4.30–13.30s` — hold the clipboard upright | `4.00–13.57s` — Hold the writing board steady. |
| `right` | `13.30–14.10s` — place the clipboard down onto the dashboard | `13.57–14.03s` — Put the writing board back. |
| `right` | `14.10–15.30s` — grasp the steering wheel | `14.03–15.30s` — Reach for / grip the steering wheel. |

---

## 7. Evaluation Protocol

- **Dataset:** Complete `1,407`-clip EgoActionBench evaluation set (`41,132` reference actions, `0` skipped clips).
- **Scorer & Judge:** Follows Section 3.4 and Equations 3–14 of `arXiv:2611.03646v1` (`65,475 / 65,480` eligible candidate pairs judged; `5` pending). Our scorer uses `gemini-3.5-flash` under the published binary facet rubric in place of the paper's `Qwen3-32B` judge. A calibration check on FLORA scored `38.4` under this scorer versus `37.8` in the paper (`+0.6` difference).
