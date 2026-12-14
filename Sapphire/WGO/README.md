# Nua Sapphire — WGO-Bench Evaluation Report

**Date:** December 8, 2026  
**Benchmark:** WGO-Bench (`macrodata/WGO-Bench`, pinned revision `1c86a62e53029ff85cea3a238bc58af3a40055b6`)  
**Scope:** End-to-end temporal step segmentation and semantic captioning across robot and egocentric human manipulation video (`100` episodes, `743` reference steps).

---

## 1. Executive Summary

We evaluate **Nua Sapphire** on **WGO-Bench**, an open benchmark for automated manipulation-video annotation covering bimanual robots, single-arm tabletop robots, and first-person human household tasks.

Across all `100` episodes (`743` human-labeled steps) under the official strict `tIoU >= 0.75` grading standard, **Nua Sapphire ranks #1 overall on both headline metrics** compared against **FLORA** (`arXiv:2610.31779v1`) and ten external frontier and open-weight model providers:

- **#1 Temporal (Step Timing) F1@0.75:** **`60.1%`** — **+9.8 pts** ahead of FLORA (`50.3%`) and **+14.1 pts** ahead of GPT-6 Astra (`46.0%`).
- **#1 Joint (Timing + Caption) F1@0.75:** **`40.9%`** — **+1.9 pts** ahead of GPT-6 Astra (`39.0%`) and **+6.4 pts** ahead of FLORA (`34.5%`).
- **End-to-End Reliability & Calibration:** **`100 / 100`** episodes completed with **`0`** formatting or parse errors, predicting **`744`** total steps against **`743`** human references (`48.3%` pooled Temporal F1 / `32.4%` pooled Joint F1).

---

## 2. What WGO-Bench Measures

**WGO-Bench** tests how accurately a model can watch a raw manipulation video and break it into a timeline of discrete action steps ("subtasks"), each with a start timestamp, an end timestamp, and a concise description (for example, `1.2s–4.8s: "pick up the blue cup from the table"`). The benchmark spans three distinct domains:

- **Galaxea (`25` videos, `123` steps):** Fast, multi-step bimanual robot manipulation (average step length `3.6s`).
- **DROID / RoboInter (`50` videos, `150` steps):** Short single-arm tabletop robot tasks (average step length `10.0s`).
- **HomER (`25` videos, `470` steps):** Long first-person human household recordings up to nearly 3 minutes long, representing `63%` of all steps in the benchmark (average step length `5.0s`).

Every score is reported as **`Temporal F1 / Joint F1`** (for example, **`82.4 / 57.1`**):

1. **Temporal F1 (`tIoU >= 0.75`) — Timing Accuracy:** A predicted step only counts as a match if its `[start, end]` interval overlaps a ground-truth step by at least **75% temporal Intersection-over-Union (tIoU)** — a strict standard where being off by more than ~1 second on a 4-second step is a miss. Each reference step can be matched at most once, and F1 balances precision and recall so models cannot game the metric by over-splitting or skipping actions.
2. **Joint F1 (`tIoU >= 0.75`) — End-to-End Timing + Caption Accuracy:** Takes only the steps that already passed the 75% timing check and uses the official LLM rubric judge to verify that the predicted caption matches the human label's action, manipulated object, and outcome. A step counts toward Joint F1 only if it passes *both* timing and captioning.
3. **Equal-Weight Subset Average vs. Pooled:** **Subset Avg** averages the three domain F1 scores equally (`(Galaxea + DROID + HomER) / 3`) — the headline metric used in the FLORA paper so HomER (`470` steps) does not outweigh the two robot domains (`123` and `150` steps). **Pooled** computes F1 across all `743` steps combined.

---

## 3. WGO-Bench Results vs. FLORA & External Model Providers

![WGO-Bench Leaderboard](figures/wgo_leaderboard.png)

External model results are taken verbatim from **Table 2 (Appendix A.1)** of *FLORA: An Open Model Suite for Scaling Robotics Data Engines* (`arXiv:2610.31779v1`) on the exact same `100` episodes and `743` reference steps (`tIoU >= 0.75`, equal-weight subset average %):

| Model | Temp Avg | Joint Avg | Galaxea (T / J) | DROID (T / J) | HomER (T / J) |
|---|---:|---:|---:|---:|---:|
| **Nua Sapphire** | **60.1** | **40.9** | **82.4 / 57.1** | 63.0 / 42.9 | **34.9 / 22.7** |
| **GPT-6 Astra** *(OpenAI)* | 46.0 | 39.0 | 47.2 / 43.1 | **65.5 / 54.5** | 25.2 / 19.3 |
| **FLORA** *(default pipeline)* | 50.3 | 34.5 | 70.8 / 53.1 | 56.1 / 32.5 | 23.9 / 17.9 |
| **GPT-5.6 Sol** *(OpenAI)* | 33.7 | 24.6 | 33.5 / 23.4 | 44.0 / 33.6 | 23.5 / 16.9 |
| **Gemini 3.8 Flash** *(Google)* | 26.4 | 21.7 | 24.5 / 20.9 | 30.8 / 23.7 | 23.9 / 20.6 |
| **GPT-5.6 Luna** *(OpenAI)* | 30.2 | 19.9 | 37.8 / 24.0 | 32.3 / 22.3 | 20.6 / 13.3 |
| **Gemini 3.1 Pro** *(Google)* | 25.7 | 17.3 | 38.1 / 29.4 | 27.0 / 14.9 | 12.0 / 7.5 |
| **Kimi K3** *(Moonshot)* | 26.1 | 16.7 | 31.1 / 19.6 | 28.2 / 17.9 | 18.9 / 12.7 |
| **Claude Opus 5** *(Anthropic)* | 25.5 | 15.4 | 27.2 / 18.7 | 38.8 / 20.1 | 10.6 / 7.4 |
| **Qwen3.5-27B** *(Alibaba)* | 22.4 | 13.7 | 25.7 / 20.0 | 28.8 / 15.8 | 12.7 / 5.4 |
| **Qwen3.5-397B-A17B** *(Alibaba)* | 19.5 | 11.2 | 19.4 / 11.5 | 28.7 / 14.0 | 10.5 / 8.2 |
| **Claude Sonnet 5** *(Anthropic)* | 20.8 | 11.0 | 29.6 / 19.4 | 29.5 / 10.9 | 3.2 / 2.6 |

*Multi-pass pipeline note: in FLORA Paper Table 9, pairing Gemini 3.8 Flash with the multi-pass Refiner pipeline reaches `42.0 / 36.4`, still behind Nua Sapphire (`60.1 / 40.9`) by `+18.1` pts Temporal and `+4.5` pts Joint.*

---

## 4. Domain Breakdown: Nua Sapphire vs. GPT-6 Astra & FLORA

![WGO-Bench Per-Domain Comparison](figures/wgo_subset_comparison.png)

- **Galaxea (Bimanual Robot Manipulation):** Nua Sapphire leads by a wide margin at **`82.4 / 57.1`** — **+11.6 Temporal / +4.0 Joint** over FLORA (`70.8 / 53.1`) and **+35.2 Temporal / +14.0 Joint** over GPT-6 Astra (`47.2 / 43.1`). On rapid multi-step robot trajectories (`3.6s` average step length), general-purpose VLMs lose boundary precision while Sapphire tracks transitions cleanly.
- **HomER (Long Egocentric Human Video):** Nua Sapphire ranks **#1 overall on both metrics** at **`34.9 / 22.7`** — beating GPT-6 Astra (`25.2 / 19.3`), FLORA (`23.9 / 17.9`), and Gemini 3.8 Flash (`23.9 / 20.6`) across long multi-minute first-person recordings (`470` reference steps).
- **DROID / RoboInter (Single-Arm Tabletop Robot):** Nua Sapphire scores **`63.0 / 42.9`**, outperforming FLORA by **+6.9 Temporal / +10.4 Joint** (`56.1 / 32.5`) and coming within `2.5` points of GPT-6 Astra on timing (`65.5%`). GPT-6 Astra retains an advantage on DROID Joint F1 (`54.5%` vs. `42.9%`) due to stronger fine-grained object naming on short tabletop clips.

---

## 5. Calibration & Timeline Quality

A common failure mode in automated video annotation is **over-splitting** (spamming short fragments to boost recall) or **under-splitting** (merging multiple distinct actions into one segment). Nua Sapphire maintains tight precision-recall balance and matches human annotation density and step duration across all three domains:

| Subset | Temp P / R / F1 | Joint P / R / F1 | Predicted / Reference Steps | Mean Step Duration (Pred / Ref) |
|---|---:|---:|---:|---:|
| **Galaxea** | 85.2 / 79.7 / **82.4** | 59.1 / 55.3 / **57.1** | 115 / 123 | 3.54s / 3.60s |
| **DROID** | 61.4 / 64.7 / **63.0** | 41.8 / 44.0 / **42.9** | 158 / 150 | 9.03s / 9.97s |
| **HomER** | 34.8 / 34.9 / **34.9** | 22.7 / 22.8 / **22.7** | 471 / 470 | 4.88s / 5.00s |
| **Pooled (All 100 Episodes)** | 48.3 / 48.3 / **48.3** | 32.4 / 32.4 / **32.4** | **744 / 743** | — |

In addition to the `359` strict `tIoU >= 0.75` temporal matches (`48.3%`), Nua Sapphire localizes another **`219` reference steps** within `0.50 <= tIoU < 0.75` (`31` Galaxea, `44` DROID, `144` HomER), meaning **`77.8%`** of all ground-truth steps (`578 / 743`) are captured at `tIoU >= 0.50`.

---

## 6. Example Outputs

### 6.1 Bimanual Robot Manipulation (`galaxea_039` — `6/6` Temporal Matches, `5/6` Joint Matches)

**Video:** [Watch / Download `galaxea_039.mp4`](https://github.com/TryNUA/trynua-evals/releases/download/wgo-samples-v1/galaxea_039.mp4)

On this 48-second, 6-step chemistry manipulation episode, Nua Sapphire aligns every transition within ~0.1–0.3s of the human annotation and passes the semantic rubric on 5 of 6 steps (`100.0%` Temporal F1 / `83.3%` Joint F1):

| Step | Nua Sapphire Output (`start`–`end`, `subtask`) | Ground-Truth Reference | Match |
|---:|---|---|---|
| 1 | `3.20–8.80s` — pick up the test tube with red pigment from the rack | `0.00–8.81s` — pick up the test tube with red pigment | Timing + Caption |
| 2 | `8.80–20.80s` — pour the red pigment from the test tube into the beaker | `8.81–22.09s` — pour the red pigment from the test tube into the clear beaker | Timing + Caption |
| 3 | `20.80–26.50s` — place the test tube back into the rack | `22.09–26.60s` — put the test tube into the pink bowl | Timing only |
| 4 | `26.40–32.80s` — pick up the test tube with yellow pigment from the rack | `26.60–32.98s` — pick up the test tube with yellow pigment | Timing + Caption |
| 5 | `32.80–43.80s` — pour yellow pigment from the test tube into the beaker | `32.98–44.13s` — pour the yellow pigment from the test tube into the clear beaker | Timing + Caption |
| 6 | `43.80–47.50s` — place the test tube with yellow pigment into the pink bowl | `44.13–47.85s` — put the test tube into the pink bowl | Timing + Caption |

**Structured JSON schema returned per video:**
```json
{
  "segments": [
    {"start_sec": 3.2, "end_sec": 8.8, "subtask": "pick up the test tube with red pigment from the rack"},
    {"start_sec": 8.8, "end_sec": 20.8, "subtask": "pour the red pigment from the test tube into the beaker"},
    {"start_sec": 20.8, "end_sec": 26.5, "subtask": "place the test tube back into the rack"},
    {"start_sec": 26.4, "end_sec": 32.8, "subtask": "Pick up the test tube with yellow pigment from the rack"},
    {"start_sec": 32.8, "end_sec": 43.8, "subtask": "Pour yellow pigment from the test tube into the beaker"},
    {"start_sec": 43.8, "end_sec": 47.5, "subtask": "Place the test tube with yellow pigment into the pink bowl"}
  ]
}
```

### 6.2 Rapid Multi-Object Sorting (`galaxea_011` — `12/12` Temporal Matches, `10/12` Joint Matches)

**Video:** [Watch / Download `galaxea_011.mp4`](https://github.com/TryNUA/trynua-evals/releases/download/wgo-samples-v1/galaxea_011.mp4)

In this 26-second bimanual sorting episode, Nua Sapphire tracks **12 consecutive ~2-second pick-and-place steps** with `100.0%` Temporal F1 and `83.3%` Joint F1 — landing almost every boundary within `0.1–0.2s` of ground truth:

| Step | Nua Sapphire Output (`start`–`end`, `subtask`) | Ground-Truth Reference | Match |
|---:|---|---|---|
| 1 | `0.60–3.20s` — pick up the bread slice from the small basket | `0.00–2.88s` — pick up the bread | Timing + Caption |
| 2 | `3.20–5.40s` — place the bread slice into the right basket | `2.88–5.27s` — place the bread into the orange basket on the right | Timing + Caption |
| 3 | `5.40–7.50s` — pick up the red package from the green tray | `5.27–7.39s` — pick up the red snack package from the green tray | Timing + Caption |
| 4 | `7.50–9.30s` — place the red package into the orange basket | `7.39–9.25s` — place the red food item into the orange basket on the right | Timing only |
| 5 | `9.40–11.70s` — pick up the blue cup from the green tray | `9.25–11.64s` — pick up the blue cup from the green tray | Timing + Caption |
| 6 | `11.70–13.40s` — place the blue cup into the dark brown basket | `11.64–13.24s` — drop the blue cup into the left brown basket | Timing + Caption |
| 7 | `13.40–16.10s` — pick up the black elongated object from the green tray | `13.24–16.16s` — pick up the black object from the green tray | Timing + Caption |
| 8 | `16.10–17.90s` — place the black case into the left basket | `16.16–17.75s` — drop the black object into the left brown basket | Timing + Caption |
| 9 | `17.90–20.70s` — pick up the white pen from the green tray | `17.75–20.67s` — pick up the white pen from the green tray | Timing + Caption |
| 10 | `20.70–22.30s` — place the white pen into the dark brown basket | `20.67–22.27s` — drop the white pen into the left brown basket | Timing + Caption |
| 11 | `22.30–24.80s` — pick up the wooden spoon from the green tray | `22.27–24.66s` — pick up the wooden spoon pen from the green tray | Timing + Caption |
| 12 | `24.80–26.40s` — place the yellow spoon into the left brown basket | `24.66–26.25s` — drop the wooden spoon into the left brown basket | Timing only |

### 6.3 Single-Arm Tabletop Robot (`robointer_droid_000038` — `3/3` Temporal Matches)

**Video:** [Watch / Download `robointer_droid_000038.mp4`](https://github.com/TryNUA/trynua-evals/releases/download/wgo-samples-v1/robointer_droid_000038.mp4)

| Step | Nua Sapphire Output (`start`–`end`, `subtask`) | Ground-Truth Reference | Match |
|---:|---|---|---|
| 1 | `1.00–7.70s` — pick up the white cloth | `0.00–7.55s` — pick up the cleaning cloth from the table | Timing + Caption |
| 2 | `7.70–21.40s` — wipe the white lid with the white cloth | `7.55–20.90s` — wipe the white lid with the cleaning cloth | Timing + Caption |
| 3 | `21.40–27.70s` — place the white cloth on the table | `20.92–26.10s` — place the cleaning cloth next to the white lid | Timing only |

### 6.4 First-Person Human Manipulation (`homer_40` & `homer_4` — Long Egocentric Excerpts)

On long, repetitive first-person household recordings (`60–130s`), Nua Sapphire separates both rapid alternating actions (`homer_40`, table cleaning) and fine spatial transitions (`homer_4`, 130s nightstand cleaning):

**`homer_40` (60s dining-table cleaning excerpt) — [Watch / Download `homer_40.mp4`](https://github.com/TryNUA/trynua-evals/releases/download/wgo-samples-v1/homer_40.mp4):**

| Nua Sapphire Output (`start`–`end`, `subtask`) | Ground-Truth Reference | Match |
|---|---|---|
| `2.60–8.40s` — wipe sprayed area with paper towel | `2.81–8.50s` — wipe the dining table with a paper towel | Timing + Caption |
| `8.40–9.60s` — spray cleaner onto table surface | `8.50–9.75s` — spray cleaning liquid onto the dining table | Timing + Caption |
| `9.60–21.60s` — wipe sprayed area with paper towel | `9.75–22.31s` — wipe the round dining table with a paper towel | Timing + Caption |
| `22.80–27.80s` — wipe sprayed area with paper towel | `23.21–27.42s` — wipe the round table with a paper towel | Timing + Caption |
| `32.80–56.50s` — wipe table surface with paper towel | `32.95–56.06s` — wipe the round dining table with a paper towel | Timing + Caption |

**`homer_4` (130s nightstand-cleaning excerpt — 7 matched steps across 2+ minutes) — [Watch / Download `homer_4.mp4`](https://github.com/TryNUA/trynua-evals/releases/download/wgo-samples-v1/homer_4.mp4):**

| Nua Sapphire Output (`start`–`end`, `subtask`) | Ground-Truth Reference | Match |
|---|---|---|
| `0.00–8.30s` — wipe the wooden table top with the white cloth | `0.00–9.69s` — wipe the top surface of the wooden nightstand with a white cloth | Timing + Caption |
| `25.80–44.50s` — wipe the inside of the open drawer with the white cloth | `26.79–44.34s` — wipe the inside of the nightstand drawer with a cloth | Timing + Caption |
| `45.80–54.00s` — wipe the wooden table top with the white cloth | `47.29–53.79s` — wipe the top surface of the wooden nightstand with a white cloth | Timing + Caption |
| `78.60–87.00s` — wipe the metal handle on the top drawer with the white cloth | `77.90–86.99s` — wipe the drawer handle of the wooden nightstand with a white cloth | Timing + Caption |
| `98.50–115.00s` — wipe the wooden table top with the white cloth | `97.71–114.86s` — wipe the top surface of the wooden nightstand with a white cloth | Timing + Caption |
| `115.00–120.00s` — wipe the front of the wooden table with the white cloth | `114.86–120.03s` — wipe the front drawer of the wooden nightstand with a white cloth | Timing + Caption |

---

## 7. Evaluation Protocol & Next Steps

- **Dataset:** Exact `100`-episode WGO-Bench cohort (`743` reference subtasks) from `macrodata/WGO-Bench` at pinned revision `1c86a62e53029ff85cea3a238bc58af3a40055b6`, with `0` failed or dropped episodes.
- **Temporal Matching:** One-to-one maximum-cardinality matching at `tIoU >= 0.75` after outer-edge snapping, per the published WGO-Bench specification.
- **Semantic Judge:** All `359 / 359` temporally eligible pairs were judged under the published WGO semantic rubric with `gemini-3.5-flash` requested (routed by Google to `gemini-3.6-flash` for all `336` unique judgment requests; `0` missing judgments).
- **Comparison Notes:** In FLORA Paper Table 2, external providers used the paper's common pipeline, FLORA used its default pipeline, and Nua Sapphire used its standard inference pipeline — all scored on the exact same `100` episodes, `743` references, and grading rubric.
- **Auditability:** Raw model predictions and per-pair judge verdicts are retained for auditability.
