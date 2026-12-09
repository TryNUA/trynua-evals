# Nua Evaluations

Public evaluation reports and benchmark results for **Nua Sapphire**, Nua's video action segmentation and captioning model for robotics and first-person human video.

## Benchmarks

| Benchmark | Domain | Scale | Nua Sapphire Result | Report |
|---|---|---|---:|---|
| **WGO-Bench** | Bimanual robot, single-arm robot, and first-person human subtasks | 100 episodes / 743 steps | **60.1% Temporal F1 / 40.9% Joint F1** (#1 overall on both) | [wgo/README.md](wgo/README.md) |
| **EgoActionBench** | Dense per-hand (`left`, `right`, `both`) first-person human actions | 1,407 clips / 41,132 actions | **53.5 EgoActionScore** (`58.1` Semantic / `48.9` Temporal, #2 overall) | [ego-action-bench/README.md](ego-action-bench/README.md) |

## Repository Structure

```text
.
├── README.md
├── wgo/
│   ├── README.md
│   └── figures/
└── ego-action-bench/
    ├── README.md
    └── figures/
```

## Sample Videos

Sample MP4 videos referenced in each report are hosted as GitHub Release assets:
- **WGO-Bench samples:** [`wgo-samples-v1`](https://github.com/TryNUA/trynua-evals/releases/tag/wgo-samples-v1)
- **EgoActionBench samples:** [`eab-samples-v1`](https://github.com/TryNUA/trynua-evals/releases/tag/eab-samples-v1)
