# Task: Root Cause Ranking

## Overview

Given a failure episode and observed evidence, the goal is to **rank root-cause categories** by their likelihood of being the primary cause of the episode. This task is more similar to existing RCA benchmarks and serves as a bridge between prior work and the more precise initiating-event identification task.

---

## Task Definition

| Item | Description |
|---|---|
| **Task type** | Ranked classification |
| **Input** | Observed evidence streams for one episode |
| **Output** | A ranked list of `root_cause_code` values from `taxonomy/root_cause_taxonomy.csv` |
| **Ground truth** | `primary_root_cause_code` in `annotations.csv` |
| **Evaluation unit** | One episode |

---

## Input Files

For each episode, a model receives:

- `data/events.csv` — filtered to the episode, observed events only
- `data/evidence_index.csv` — filtered to the episode and observability condition
- `data/assets.csv` — filtered to the episode
- `taxonomy/root_cause_taxonomy.csv` — full controlled vocabulary of valid codes
- Raw evidence artifacts under `evidence/<episode_id>/`

---

## Output Format

A model should output a ranked list:

```json
{
  "episode_id": "EP001",
  "ranked_root_cause_codes": [
    {"rank": 1, "code": "SCHEMA_DRIFT", "confidence": 0.82},
    {"rank": 2, "code": "ACCESS_DENIED", "confidence": 0.11},
    {"rank": 3, "code": "OOM_KILL", "confidence": 0.07}
  ]
}
```

---

## Evaluation Metrics

| Metric | Description |
|---|---|
| **Top-1 accuracy** | Fraction of episodes where top-ranked code matches ground truth |
| **Top-3 accuracy** | Ground truth is within top 3 ranked codes |
| **MRR** | Mean Reciprocal Rank of the correct code |
| **Category accuracy** | Correct root-cause category (data / compute / orchestration / security) even if exact code differs |

Report metrics broken down by **observability condition** and **root-cause category**.

---

## Baseline Approaches

- **Majority class** baseline
- **Layer-match heuristic** — rank codes from the layer with the most observed events
- **Keyword-match from logs** — match log keywords to taxonomy descriptions
- **Embedding similarity** — embed event summaries and match to taxonomy descriptions

---

## Related Files

| File | Role |
|---|---|
| `data/episodes.csv` | Episode metadata |
| `data/events.csv` | Timestamped events (input) |
| `data/annotations.csv` | Ground truth root cause code (evaluation only) |
| `taxonomy/root_cause_taxonomy.csv` | Valid root cause codes |
| `splits/` | Train / val / test splits |

