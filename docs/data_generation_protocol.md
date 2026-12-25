# Data Generation Protocol

## Purpose

This document describes how failure episodes, evidence artifacts, and benchmark labels are created for the `pipe_rca_obs` dataset. It is intended to make dataset construction transparent, reproducible, and auditable.

This protocol is written for a benchmark whose primary unit of analysis is a **failure episode**. A failure episode is one bounded incident with a start time, end time, one adjudicated initiating event, one or more propagation steps, one or more impacted assets, and one or more evidence artifacts.

## Scope of this protocol

This protocol covers:
- episode construction;
- asset and pipeline modeling;
- event generation and normalization;
- latent-truth creation;
- observed-view derivation;
- evidence corruption for missing, delayed, and contradictory conditions;
- annotation handoff;
- quality checks before release.

This protocol does **not** define task metrics or train/validation/test evaluation rules. Those should be described separately in task and evaluation documents.

## Dataset construction principles

The benchmark is designed around the following principles:

1. **Episode-centered design**: the benchmark represents incidents, not isolated alerts.
2. **Initiating-event focus**: the core target is the event that started the failure cascade, not merely the first visible symptom.
3. **Cross-layer evidence**: each episode should include evidence across multiple layers whenever available, especially data, compute, orchestration, and security/access.
4. **Latent truth and observed view**: dataset builders retain the full causal story, while released benchmark views may hide, delay, or distort parts of that story.
5. **Reproducibility**: every released label should be traceable to a documented construction and adjudication process.

## Supported data source strategies

Use one of the following dataset construction routes.

### Route A. Synthetic but realistic generation

Use a controlled pipeline topology and simulate failures by injecting initiating events, propagation dynamics, and evidence artifacts.

Use this route when:
- open sharing of raw enterprise telemetry is not possible;
- strong control over ground truth is required;
- systematic corruption experiments are a first-class benchmark goal.

### Route B. Hybrid construction

Use real or publicly shareable workflow traces, logs, or topologies as the base context, then inject benchmark faults and complete the episode with expert annotation.

Use this route when:
- some realistic operational structure is available;
- full real incident release is restricted;
- higher realism is desired without sacrificing label control.

## Recommended release strategy

For the first public release, prefer a **synthetic or hybrid benchmark** rather than a raw enterprise incident dump. This improves legal shareability, protects sensitive infrastructure details, and makes the dataset easier to validate and redistribute.

## Step-by-step generation workflow

## Step 1. Define the benchmark universe

Before generating episodes, define the reusable benchmark universe.

### 1.1 Define pipeline topologies

Create a catalog of representative enterprise-style pipelines. Include a mix of:
- batch pipelines;
- streaming pipelines;
- hybrid pipelines;
- simple linear DAGs;
- branched DAGs;
- multi-hop dependency patterns.

Each topology should specify:
- pipeline identifier;
- assets involved;
- upstream/downstream dependencies;
- expected orchestration structure;
- expected evidence-producing systems.

### 1.2 Define assets

Populate `assets.csv` with stable identifiers for assets that may participate in incidents. Include at least the following categories when relevant:
- dataset;
- table;
- topic;
- job;
- task;
- service;
- pod or container;
- DAG;
- secret;
- role or policy.

Every asset should be assigned a layer such as `data`, `compute`, `orchestration`, `security`, or `observability`.

### 1.3 Define the taxonomy set

Freeze the controlled vocabularies used by the release before large-scale data generation begins. At minimum, finalize:
- root-cause taxonomy;
- impact taxonomy;
- layer taxonomy;
- evidence-type taxonomy.

This prevents category drift across episodes.

## Step 2. Create latent-truth incident templates

A latent-truth template is the full causal incident story before any observability corruption is applied.

Each template should contain:
- one initiating event;
- one or more downstream events;
- one manifestation event if the incident becomes externally visible;
- one or more impacted assets;
- causal or propagation edges between events;
- expected evidence artifacts linked to the events.

### 2.1 Required latent-truth elements

For every episode, latent truth must define:
- `initiating_event_id`;
- `episode_start_ts`;
- `episode_end_ts`;
- the full event sequence;
- the propagation graph;
- the primary root-cause code;
- the primary impacted asset;
- the impact type.

### 2.2 Example latent-truth pattern

Example pattern:
1. A secret rotation introduces invalid credentials.
2. A scheduled extraction task fails authentication.
3. Retries increase queue delay.
4. A downstream transformation misses its freshness target.
5. An SLA alert fires.

In this example, the secret rotation is the **initiating event**, while the SLA alert is only a later symptom.

## Step 3. Generate episode records

Create one row in `episodes.csv` per incident.

### 3.1 Episode boundary rules

Use these rules consistently:
- `episode_start_ts`: the time of the initiating event;
- `episode_end_ts`: the time the cascade ends or containment is achieved;
- `observation_window_start_ts`: include pre-failure context, typically before the initiating event;
- `observation_window_end_ts`: include post-failure context long enough to capture manifestation and early recovery.

A practical default is 60 minutes of pre-failure context and 60 minutes of post-failure context, unless the scenario requires another window.

### 3.2 Episode metadata to populate

For each episode, populate at least:
- `episode_id`;
- `pipeline_id`;
- `environment`;
- `system_type`;
- `initiating_event_id`;
- `manifestation_event_id` if applicable;
- `primary_impacted_asset_id`;
- `root_cause_code`;
- `impact_code`;
- `severity`;
- missingness, delay, and contradiction profiles;
- `observable_evidence_fraction`.

## Step 4. Generate event records

Create one row in `events.csv` per timestamped event in the latent-truth incident.

### 4.1 Event creation rules

Each event should have:
- a stable `event_id`;
- a timestamp;
- one associated asset;
- one layer label;
- one normalized event type;
- one source system;
- one evidence type;
- a short normalized summary.

### 4.2 Event normalization

Normalize events into a consistent schema even if they originate from heterogeneous systems. Preserve the original evidence in raw artifacts where possible, but expose benchmark-friendly normalized fields in `events.csv`.

### 4.3 Initiating and manifestation flags

Exactly one event in each episode should have `is_initiating_event=true`.

Zero or one event should have `is_manifestation_event=true`, depending on whether the incident has a clearly defined first visible symptom.

### 4.4 Latent-truth completeness rule

All events that are causally relevant to the benchmark label should appear in the latent-truth event set, even if some are hidden later from the observed benchmark view.

## Step 5. Create propagation edges

Create one row in `propagation_edges.csv` per directed causal or propagation relation.

### 5.1 Edge creation rules

Each edge must specify:
- `src_event_id`;
- `dst_event_id`;
- `edge_type` such as `causes`, `enables`, `amplifies`, `masks`, or `delays`;
- `lag_sec`;
- `evidence_basis`;
- edge confidence.

### 5.2 Graph quality rule

The propagation graph should be acyclic unless the scenario explicitly models feedback loops and the release documentation explains how to interpret them.

### 5.3 Minimal graph completeness

There must be at least one directed path from the initiating event to the manifestation event when a manifestation event is present.

## Step 6. Create evidence artifacts

For every event or episode context, create or link one or more evidence artifacts and register them in `evidence_index.csv`.

### 6.1 Supported evidence modalities

Use normalized, parseable formats whenever possible. Recommended evidence types include:
- logs;
- metrics;
- traces;
- lineage snapshots;
- orchestration state records;
- security or audit events;
- config or deployment diffs;
- alerts.

### 6.2 Evidence file requirements

Every artifact should have:
- stable `evidence_id`;
- relative file path;
- machine-readable format where possible;
- associated episode identifier;
- linked event identifier when applicable;
- time bounds when applicable.

### 6.3 Raw versus normalized artifacts

If both raw and normalized artifacts are provided, document the relationship clearly. The benchmark should be usable from normalized tables alone, but richer artifacts may be supplied for advanced users.

## Step 7. Derive the observed benchmark views

After latent truth is complete, derive released benchmark views that simulate partial observability.

### 7.1 Conceptual rule

- **Latent truth** is the full internal causal story used for dataset construction and evaluation.
- **Observed view** is the subset or transformed version of evidence that a diagnosis system receives.

### 7.2 Implementation rule

Represent observed visibility through released tables and flags such as:
- `events.csv.is_observed`;
- `events.csv.observation_delay_sec`;
- `events.csv.contradiction_flag`;
- `evidence_index.csv.observed_view`.

If the repository later separates latent and observed folders, keep the same semantics and document the mapping.

## Step 8. Apply evidence corruption protocols

This benchmark explicitly studies diagnosis under partial observability. Corruption protocols should therefore be systematic and reproducible.

### 8.1 Missing evidence

To generate missing-evidence conditions:
- remove selected events from the observed view;
- remove selected artifacts from `evidence_index.csv` for the released view;
- reduce visibility across one or more layers.

Recommended labels:
- `none`;
- `light`;
- `medium`;
- `heavy`.

### 8.2 Delayed evidence

To generate delayed-evidence conditions:
- keep the event in truth;
- set a positive `observation_delay_sec`;
- shift the artifact or signal to appear after the event occurred.

Recommended labels:
- `none`;
- `short`;
- `medium`;
- `long`.

### 8.3 Contradictory evidence

To generate contradictory conditions:
- create multiple artifacts or event summaries that imply incompatible explanations;
- link them with a shared contradiction group identifier;
- set `contradiction_flag=true` where appropriate.

Recommended labels:
- `none`;
- `mild`;
- `severe`.

### 8.4 Corruption safety rule

Do not corrupt an episode so heavily that the benchmark label becomes impossible to justify even after adjudication. Every released episode should retain enough evidence to support the annotated truth, even if the task is difficult.

## Step 9. Compute benchmark metadata fields

After corruption is applied, compute release-level metadata.

Populate or recompute at least:
- `missing_evidence_profile`;
- `delayed_evidence_profile`;
- `contradiction_profile`;
- `observable_evidence_fraction`.

The `observable_evidence_fraction` should be computed from the proportion of causally relevant evidence that remains available in the observed view according to the release policy.

## Step 10. Handoff for annotation and adjudication

Once the episode and evidence are generated, pass the package to the annotation workflow.

Annotators should receive:
- the observed benchmark view;
- the annotation guidelines;
- episode metadata needed for labeling;
- any allowed context specified by the release policy.

Annotators should **not** receive hidden latent-truth fields when performing the benchmark-facing labels.

After independent annotation, record the final adjudicated labels in `annotations.csv`.

## Step 11. Run quality checks

Before any episode is included in a release, apply validation checks.

### 11.1 Structural checks

Verify that:
- every `episode_id` referenced in child tables exists in `episodes.csv`;
- every `event_id` referenced in edges or evidence exists in `events.csv`;
- every `asset_id` referenced in `events.csv` exists in `assets.csv`;
- timestamps are parseable and time-ordered within each episode.

### 11.2 Semantic checks

Verify that:
- each episode has exactly one initiating event;
- no episode has more than one manifestation event unless explicitly allowed by the release policy;
- the initiating event timestamp matches `episode_start_ts`;
- the initiating event belongs to the same episode as all linked propagation edges;
- observed-view profiles are consistent with visibility flags and delays.

### 11.3 Annotation checks

Verify that:
- `annotations.csv` agrees with episode-level truth fields;
- confidence values are within range;
- adjudication status is valid;
- free-text summaries are non-empty and interpretable.

## Step 12. Create splits and release metadata

After validation, assign episodes to benchmark splits such as train, validation, and test.

Use split rules that avoid leakage across highly similar templates, pipelines, or duplicated corruption variants when possible.

Before release, finalize:
- `README.md`;
- `dataset_card.md`;
- `CITATION.cff`;
- repository license;
- schema files;
- taxonomy files;
- checksums or manifests if used.

## Recommended provenance fields

To improve reproducibility, maintain internal provenance records for:
- template identifier;
- generation route (`synthetic` or `hybrid`);
- generator version;
- corruption protocol version;
- annotation guideline version;
- release version.

These may be stored internally or added to release metadata if appropriate.

## Worked example

A simplified episode may be generated as follows:

1. Define a pipeline with an extraction task, a transformation task, and a dashboard refresh dependency.
2. Inject an initiating event: secret rotation with invalid credentials at 01:00.
3. Generate downstream task failures at 01:05 and 01:10.
4. Generate a freshness breach at 01:20.
5. Generate an alert at 01:25.
6. Record the full latent-truth chain.
7. Create a delayed observed view in which the secret-rotation audit event appears at 01:18 instead of 01:00.
8. Mark the extraction failure as the manifestation event if it is the first externally visible failure.
9. Adjudicate the initiating event as the secret rotation, not the later alert.

This example illustrates why episode construction must separate causal initiation from symptom visibility.

## What should be stable across releases

The following should remain stable unless a major release changes the benchmark specification:
- identifier conventions;
- core file names;
- controlled vocabulary meanings;
- interpretation of initiating and manifestation event labels;
- semantics of missing, delayed, and contradictory evidence profiles.

## What may evolve across releases

The following may grow over time:
- number of episodes;
- number of pipeline templates;
- number of evidence artifacts;
- supported source systems;
- additional task definitions;
- richer observed-view variants.

## Repository user notes

Users of the public repository should treat this document as the authoritative description of how released episodes were constructed. If a future paper, notebook, or example script uses shorthand language, this protocol takes precedence for generation details.

If any release deviates from this protocol, document the deviation in the release notes and version metadata.
