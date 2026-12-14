# Nua Evaluations

Public evaluation reports and benchmark results for **Nua Sapphire** (video action segmentation and captioning) and **Nua Hands** (egocentric stereo hand detection and 3D hand pose).

## Benchmarks

### Sapphire (Video Action Segmentation and Captioning)

| Benchmark | Domain | Scale | Nua Sapphire Result | Report |
|---|---|---|---:|---|
| **WGO-Bench** | Bimanual robot, single-arm robot, and first-person human subtasks | 100 episodes / 743 steps | **60.1% Temporal F1 / 40.9% Joint F1** (#1 overall on both) | [Sapphire/WGO/README.md](Sapphire/WGO/README.md) |
| **EgoActionBench** | Dense per-hand (`left`, `right`, `both`) first-person human actions | 1,407 clips / 41,132 actions | **53.5 EgoActionScore** (`58.1` Semantic / `48.9` Temporal, #2 overall) | [Sapphire/EAB/README.md](Sapphire/EAB/README.md) |

### Hands (Egocentric Stereo Hand Detection and 3D Pose)

| Benchmark | Domain | Scale | Nua Hands Result | Report |
|---|---|---|---:|---|
| **EHLE** | First-person stereo wearer hand detection, side ID, tracking, and 2D keypoints | 3,600 stereo clips / 727,200 frames | **87.1 AP50 / 86.4% Recall / 92.2% Precision / 0.5% Side Error** (#1 open-source AP50 & Precision) | [Hands/EHLE/README.md](Hands/EHLE/README.md) |

## Repository Structure

```text
.
├── README.md
├── Sapphire/
│   ├── WGO/
│   │   ├── README.md
│   │   └── figures/
│   └── EAB/
│       ├── README.md
│       └── figures/
└── Hands/
    └── EHLE/
        ├── README.md
        └── figures/
```

## Sample Videos

Sample MP4 videos referenced in the Sapphire reports are hosted as GitHub Release assets:
- **WGO-Bench samples:** [`wgo-samples-v1`](https://github.com/TryNUA/trynua-evals/releases/tag/wgo-samples-v1)
- **EgoActionBench samples:** [`eab-samples-v1`](https://github.com/TryNUA/trynua-evals/releases/tag/eab-samples-v1)
