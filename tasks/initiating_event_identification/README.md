# Task: Initiating Event Identification

## Overview

Given a failure episode and a set of observed evidence streams, the goal is to identify the **single event that initiated the failure cascade** — the first causally important change that set off the chain of downstream failures.

This is distinct from identifying the component that failed most visibly or the alert that fired first. The initiating event may occur significantly earlier than the manifestation event and may appear in a different layer.

---

## Task Definition

| Item | Description |
|---|---|
| **Task type** | Multi-class identification / ranking |
| **Input** | Observed evidence streams for one episode: events, metrics, logs, lineage, config diffs, audit records |
| **Output** | The predicted `event_id` of the initiating event |
| **Ground truth** | `initiating_event_id` field in `annotations.csv` |
| **Evaluation unit** | One episode |

---

## Input Files

For each episode, a model receives:

- `data/events.csv` — filtered to the episode, **observed events only** (`is_observed = true`)
- `data/evidence_index.csv` — filtered to the episode and the target observability condition
- `data/assets.csv` — filtered to the episode
- `data/propagation_edges.csv` — **withheld** in the benchmark setting (this is what the model must infer)
- Raw evidence artifacts under `evidence/<episode_id>/`

The observability condition (`full`, `masked`, `delayed`, `contradictory`) is specified per split row in `splits/`.

---

## Output Format

A model should output:

```json
{
  "episode_id": "EP001",
  "predicted_initiating_event_id": "EVT001_003",
  "confidence": 0.87,
  "reasoning": "Optional free-text explanation"
}
```

---

## Evaluation Metrics

| Metric | Description |
|---|---|
| **Exact match accuracy** | Fraction of episodes where predicted `event_id` matches ground truth exactly |
| **Top-3 accuracy** | Ground truth is within the top 3 predicted candidates |
| **MRR** | Mean Reciprocal Rank of the correct initiating event |
| **Layer accuracy** | Whether the predicted event is in the correct layer even if not the exact event |

Report all four metrics, broken down by **observability condition** (full / masked / delayed / contradictory).

---

## Baseline Approaches

- **Random event selection** from observed events
- **First observed event** heuristic
- **Lineage-only ranking** using upstream asset dependencies
- **Anomaly score ranking** using metric z-scores

---

## Important Notes

- Do **not** use `annotations.csv` as input — it contains the ground truth label.
- Do **not** use `propagation_edges.csv` as input — the propagation structure is part of what a model should infer.
- In the `masked` condition, some events are hidden (`is_observed = false`). Your model should not access those rows.
- In the `delayed` condition, some events have shifted timestamps. Use `observed_ts` rather than the original `event_ts` where applicable.
- In the `contradictory` condition, some evidence values conflict deliberately. Models should handle or flag contradictions rather than fail silently.

---

## Related Files

| File | Role |
|---|---|
| `data/episodes.csv` | Episode metadata and boundaries |
| `data/events.csv` | Timestamped events (input) |
| `data/annotations.csv` | Ground truth initiating event (evaluation only) |
| `data/evidence_index.csv` | Evidence artifact locations |
| `splits/train_episode_ids.csv` | Training split |
| `splits/val_episode_ids.csv` | Validation split |
| `splits/test_episode_ids.csv` | Test split |
| `taxonomy/root_cause_taxonomy.csv` | Root cause codes reference |
