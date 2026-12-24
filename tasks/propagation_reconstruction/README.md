# Task: Propagation Reconstruction

## Overview

Given a failure episode and observed evidence, the goal is to **reconstruct the causal propagation chain** — a directed graph of events where edges represent causal relationships such as `causes`, `enables`, `amplifies`, or `masks`. This is the most structurally complex task in PipeRCA-Obs and is unique to this benchmark among existing RCA datasets.

---

## Task Definition

| Item | Description |
|---|---|
| **Task type** | Graph reconstruction |
| **Input** | Observed events and evidence for one episode |
| **Output** | A directed graph of causal edges between event IDs |
| **Ground truth** | `propagation_edges.csv` filtered to the episode |
| **Evaluation unit** | One episode |

---

## Input Files

For each episode, a model receives:

- `data/events.csv` — filtered to the episode, observed events only
- `data/evidence_index.csv` — filtered to the episode and observability condition
- `data/assets.csv` — filtered to the episode
- Raw evidence artifacts under `evidence/<episode_id>/`

`propagation_edges.csv` is **withheld** — it is the prediction target.

---

## Output Format

A model should output a list of predicted edges:

```json
{
  "episode_id": "EP001",
  "predicted_edges": [
    {
      "src_event_id": "EVT001_001",
      "dst_event_id": "EVT001_003",
      "edge_type": "causes",
      "confidence": 0.91
    },
    {
      "src_event_id": "EVT001_003",
      "dst_event_id": "EVT001_005",
      "edge_type": "amplifies",
      "confidence": 0.74
    }
  ]
}
```

---

## Evaluation Metrics

| Metric | Description |
|---|---|
| **Edge precision** | Fraction of predicted edges that exist in ground truth |
| **Edge recall** | Fraction of ground truth edges that were predicted |
| **Edge F1** | Harmonic mean of edge precision and recall |
| **Edge type accuracy** | Among correctly predicted edges, fraction with correct edge type |
| **Graph edit distance** | Structural similarity between predicted and ground truth graphs |
| **Initiating node accuracy** | Whether the root node of the predicted graph matches the ground truth initiating event |

Report all metrics broken down by **observability condition**.

---

## Baseline Approaches

- **Temporal ordering only** — connect events in timestamp order within each layer
- **Same-asset heuristic** — connect events that share an asset
- **Cross-layer topology** — connect events across layers using predefined dependency rules
- **LLM-based inference** — prompt an LLM with event summaries and ask it to infer causal links

---

## Important Notes

- Predicted graphs must be **directed and acyclic** (DAG). Cyclic predictions will be penalized in graph edit distance scoring.
- Edge types must come from the controlled vocabulary: `causes`, `enables`, `amplifies`, `masks`, `precedes`.
- In `masked` and `delayed` conditions, some intermediate events may be hidden or out of order. Models are expected to infer missing links rather than skip them.

---

## Related Files

| File | Role |
|---|---|
| `data/events.csv` | Timestamped events (input) |
| `data/propagation_edges.csv` | Ground truth causal graph (evaluation only) |
| `data/assets.csv` | Asset metadata |
| `data/annotations.csv` | Initiating and manifestation event IDs |
| `taxonomy/layer_taxonomy.csv` | Layer definitions |
| `splits/` | Train / val / test splits |

