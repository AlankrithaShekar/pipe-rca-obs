# PipeRCA-Obs

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25641332.svg)](https://doi.org/10.5281/zenodo.25641332)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Version](https://img.shields.io/badge/version-v0.1.1-blue.svg)](https://github.com/AlankrithaShekar/pipe-rca-obs/releases/tag/v0.1.1)
[![GitHub](https://img.shields.io/badge/GitHub-pipe--rca--obs-black?logo=github)](https://github.com/AlankrithaShekar/pipe-rca-obs)

PipeRCA-Obs is a reusable benchmark for root-cause analysis in enterprise-style data pipelines under partial observability.

The benchmark is designed for a harder question than simple culprit localization: given a failure episode and imperfect evidence, can a method identify the **initiating event** that started the failure cascade, distinguish it from the later **manifestation event**, and reconstruct how the failure propagated across system layers.

## Why this dataset exists

Many incident datasets focus on failed services, alerts, or root-cause entities. PipeRCA-Obs instead treats each sample as a **failure episode** with a labeled initiating event, affected assets, timestamped evidence, and propagation structure.

This design supports research on:
- initiating-event identification under partial observability;
- root-cause ranking across multiple assets and layers;
- propagation reconstruction over time;
- robustness to missing, delayed, and contradictory evidence.

## What one sample is

The primary unit of analysis is a **failure episode**. An episode is one bounded incident with:
- a start time and end time;
- one ground-truth initiating event;
- an optional manifestation event where failure first becomes externally visible;
- one or more impacted assets;
- one or more propagation steps;
- one or more evidence artifacts.

This means one sample is **not** a single log line, failed task, or alert. The dataset is organized around the full incident episode because the first visible failure is often not the first causally important event.

## Core concepts

### Initiating event vs manifestation event

The **initiating event** is the first event judged to be causally responsible for starting the episode. The **manifestation event** is the first event where the failure becomes externally visible to operators, downstream systems, or monitoring.

Example:
- A secret rotation breaks credentials at 01:00.
- A downstream extraction task fails at 02:00.
- An SLA alert fires at 02:20.

In that episode, the secret rotation is the **initiating event**, the task failure is the **manifestation event**, and the alert is a later symptom.

### Latent truth view vs observed view

PipeRCA-Obs uses two conceptual views.

1. **Latent truth view**: the full causal story as determined by dataset builders, including events that may be hidden from benchmark users.
2. **Observed view**: the evidence actually available to a diagnostic system in a specific benchmark setting.

This split is represented in the working schema through fields such as `events.csv.is_observed` and `evidence_index.csv.observed_view`.

Why this matters:
- A method should be evaluated on what it can infer from observed evidence, not hidden truth.
- Dataset builders still need the latent truth to score predictions against the real initiating event and propagation chain.
- The same episode can be released under different observability conditions without changing its underlying ground truth.

## Quickstart

If you are new to the dataset, use the files in this order.

1. Open `data/episodes.csv` to see the incident list and the episode-level labels.
2. Use `episode_id` to join into `data/events.csv` and inspect the timestamped event sequence.
3. Use `data/propagation_edges.csv` to reconstruct the causal cascade between events.
4. Use `data/assets.csv` to understand which datasets, jobs, services, policies, or secrets appear in the episode.
5. Use `data/evidence_index.csv` to locate the evidence artifacts tied to events and observability settings.
6. Use `data/annotations.csv` for the final adjudicated initiating-event and root-cause labels.

## Repository layout

```text
pipe_rca_obs/
  README.md
  LICENSE
  CITATION.cff
  dataset_card.md
  taxonomy/
    root_cause_taxonomy.csv
    impact_taxonomy.csv
    layer_taxonomy.csv
    evidence_type_taxonomy.csv
  schema/
    episodes_schema.json
    assets_schema.json
    events_schema.json
    evidence_index_schema.json
    propagation_edges_schema.json
    annotations_schema.json
  splits/
    train_episode_ids.csv
    val_episode_ids.csv
    test_episode_ids.csv
  data/
    episodes.csv
    assets.csv
    events.csv
    evidence_index.csv
    propagation_edges.csv
    annotations.csv
  evidence/
    metrics/
    logs/
    traces/
    lineage/
    orchestration/
    security/
    config_diffs/
  tasks/
    initiating_event_identification/
    root_cause_ranking/
    propagation_reconstruction/
  docs/
    annotation_guidelines.md
    data_generation_protocol.md
    quality_checks.md
```

The repository structure separates user-facing documentation, machine-readable schemas, benchmark tables, evidence artifacts, and task definitions so the dataset can be reused consistently.

## Core tables

### `episodes.csv`

One row represents one failure episode. This is the best starting file because it defines the unit of analysis and stores the episode-level labels and metadata.

Key fields include:
- `episode_id`: stable incident identifier;
- `pipeline_id`: pipeline or workflow identifier;
- `episode_start_ts` and `episode_end_ts`: incident boundaries;
- `observation_window_start_ts` and `observation_window_end_ts`: diagnosis context window;
- `initiating_event_id`: ground-truth initiating event;
- `manifestation_event_id`: first externally visible failure event, when available;
- `root_cause_code`, `impact_code`, and `severity`: controlled labels for benchmarking;
- `missing_evidence_profile`, `delayed_evidence_profile`, and `contradiction_profile`: observability stress settings.

### `assets.csv`

One row represents one asset participating in an episode. Assets may include datasets, tables, jobs, tasks, pods, services, DAGs, secrets, roles, or policies. This file helps users map events and impacts to concrete system objects across layers such as data, compute, orchestration, security, and observability.

Key fields include:
- `asset_id`;
- `episode_id`;
- `asset_name`;
- `asset_type`;
- `layer`;
- `parent_asset_id` for optional hierarchy links.

### `events.csv`

One row represents one timestamped event within an episode. This is the core event-sequence table used for temporal diagnosis.

Key fields include:
- `event_id`, `episode_id`, `event_ts`, and `asset_id`;
- `layer`, `event_type`, `event_subtype`, and `source_system`;
- `evidence_type` and `raw_evidence_ref`;
- `is_initiating_event` and `is_manifestation_event`;
- `is_observed` and `observation_delay_sec`;
- `contradiction_flag` and `contradiction_group_id`;
- `confidence_score`.

Operationally, `events.csv` lets you represent the full causal story while still hiding some events from the observed benchmark view.

### `propagation_edges.csv`

One row represents one causal or propagation edge between two events. This file captures how a failure moves through the system instead of only labeling a final culprit.

Key fields include:
- `src_event_id` and `dst_event_id`;
- `edge_type` such as `causes`, `enables`, `amplifies`, `masks`, or `delays`;
- `lag_sec`;
- `evidence_basis`;
- `confidence_score`.

### `evidence_index.csv`

One row represents one evidence artifact. This file links the benchmark tables to raw supporting artifacts such as metrics, logs, traces, lineage outputs, config diffs, audit events, and alerts.

Key fields include:
- `evidence_id`, `episode_id`, and optional `event_id`;
- `evidence_type`;
- `file_path` and `format`;
- `start_ts` and `end_ts` for time-bounded artifacts;
- `observed_view`, which indicates whether the artifact belongs to a `full`, `masked`, `delayed`, or `contradictory` benchmark view.

### `annotations.csv`

One row represents one episode-level adjudicated annotation record. This file stores the final labels that should be treated as benchmark ground truth after annotation or adjudication.

Key fields include:
- `annotation_id`;
- `episode_id`;
- `initiating_event_id`;
- `manifestation_event_id`;
- `primary_root_cause_code`;
- `propagation_summary`;
- `adjudication_status`;
- `annotator_count`;
- `final_confidence`.

## Benchmark tasks

### 1. Initiating-event identification

**Input:** the observed evidence for one episode.

**Output:** the event predicted to be the initiating event.

**Ground truth:** `annotations.csv.initiating_event_id` and `episodes.csv.initiating_event_id`.

### 2. Root-cause ranking

**Input:** the observed evidence for one episode.

**Output:** a ranked list of candidate root-cause events, assets, or codes, depending on task packaging.

**Ground truth:** adjudicated initiating event and primary root-cause code.

### 3. Propagation reconstruction

**Input:** the observed evidence for one episode.

**Output:** a predicted cascade graph or ordered event chain.

**Ground truth:** `propagation_edges.csv` plus the episode-level propagation summary in `annotations.csv`.

## Example episode

A representative episode might look like this:
- a secret rotation event occurs on a credential asset;
- a downstream ingestion task begins failing with permission errors;
- retries create delayed processing;
- a data freshness alert fires later on a downstream table;
- the initiating event is the secret rotation, while the manifestation event is the first failed ingestion task.

This kind of example shows why the dataset must preserve time order, cross-layer linkage, and the difference between hidden cause and visible symptom.

## Current release scope — v0.1.0

This pilot release contains:

- 100 failure episodes with fully adjudicated labels;
- 4 primary layers: data, compute, orchestration, and security;
- 21 root-cause codes across 5 categories: data quality, resource, deployment, access, and unknown;
- 4 observability conditions per episode: full, masked, delayed, and contradictory;
- 1 adjudicated initiating event per episode, distinct from the manifestation event;
- 70/15/15 train/val/test split with 400 total split rows across all conditions.

Future releases will expand episode count, add new pipeline archetypes, and introduce additional root-cause categories.



## Documentation

Use the supporting docs for deeper details.

- `dataset_card.md`: intended use, scope, limitations, ethics, and licensing notes.
- `docs/annotation_guidelines.md`: how initiating events, manifestation events, and propagation links should be labeled.
- `docs/data_generation_protocol.md`: how episodes and evidence artifacts were created or curated.
- `docs/quality_checks.md`: consistency, validation, and integrity checks for release.


## Status

This repository is a benchmark starter and pilot design for a reusable dataset release, not yet a finalized production benchmark. The core schema, episode-centered unit of analysis, and latent-truth-versus-observed-view design are already defined, but the public release should be versioned and validated before formal publication.
