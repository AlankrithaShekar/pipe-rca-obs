# Quality Checks

## Purpose and scope

This document defines the validation checks required before any `pipe_rca_obs` release is published. It is intended to ensure that the benchmark is structurally valid, semantically consistent, annotation-safe, and reproducible across releases.

These checks apply to the core benchmark tables, linked evidence artifacts, taxonomy files, schemas, and release metadata.

## Why this document exists

The benchmark is episode-centered, uses adjudicated initiating-event labels, and distinguishes latent truth from observed benchmark views. Because of that design, release quality depends on more than schema validation alone. A release must also verify that:
- identifiers are consistent across tables;
- event timing is coherent within each episode;
- each episode has exactly one initiating event;
- manifestation labels, propagation edges, and adjudicated annotations agree;
- observed-view corruption settings are correctly reflected in the released files.

## Validation layers

Use four layers of validation before publishing a release:

1. **Structural validation**: tables, schemas, file paths, identifiers, and data types are valid.
2. **Temporal and semantic validation**: timestamps, episode boundaries, label meanings, and propagation logic are coherent.
3. **Annotation validation**: final adjudicated labels are internally consistent and sufficiently justified.
4. **Release validation**: documentation, metadata, versioning, and packaged artifacts are complete.

## Files that must be checked

At minimum, validate the following:
- `data/episodes.csv`
- `data/assets.csv`
- `data/events.csv`
- `data/propagation_edges.csv`
- `data/evidence_index.csv`
- `data/annotations.csv`
- `taxonomy/*.csv`
- `schema/*.json`
- `README.md`
- `dataset_card.md`
- `docs/annotation_guidelines.md`
- `docs/data_generation_protocol.md`
- `CITATION.cff`
- `LICENSE`

## 1. Structural checks

### 1.1 Required files exist

Confirm that all required top-level files and directories are present for the release:
- benchmark tables;
- taxonomy files;
- schema files;
- documentation files;
- evidence directories or manifests;
- citation and license metadata.

### 1.2 CSV readability and header checks

Verify that every CSV:
- can be parsed without errors;
- has the expected header names;
- uses the expected delimiter and encoding;
- contains no duplicated header columns;
- contains no unnamed columns introduced by export tools.

### 1.3 Identifier integrity

Verify referential integrity across tables:
- every `episode_id` in child tables exists in `episodes.csv`;
- every `asset_id` in `events.csv` exists in `assets.csv`;
- every `src_event_id` and `dst_event_id` in `propagation_edges.csv` exists in `events.csv`;
- every `event_id` referenced in `evidence_index.csv` or `annotations.csv` exists in `events.csv` when the field is not null.

### 1.4 Uniqueness checks

Verify that the following identifiers are unique within their intended scope:
- `episode_id`
- `asset_id`
- `event_id`
- `evidence_id`
- `annotation_id`

### 1.5 Controlled vocabulary checks

Verify that coded fields only use allowed values from taxonomy files, including:
- `root_cause_code`
- `impact_code`
- `layer`
- `evidence_type`
- `edge_type`
- observability profile labels.

## 2. Temporal and semantic checks

### 2.1 Timestamp parseability

Verify that all timestamp fields:
- are parseable;
- use one documented timezone convention;
- and can be ordered consistently within each episode.

### 2.2 Episode boundary checks

For each episode, verify that:
- `episode_start_ts <= episode_end_ts`;
- `observation_window_start_ts <= episode_start_ts`;
- `observation_window_end_ts >= episode_end_ts`;
- all event timestamps fall inside the documented observation policy.

### 2.3 Initiating-event consistency

For each episode, verify that:
- exactly one event has `is_initiating_event=true`;
- that event matches `episodes.csv.initiating_event_id`;
- that event matches `annotations.csv.initiating_event_id` after adjudication;
- the initiating event timestamp is equal to `episode_start_ts` unless a documented exception exists.

### 2.4 Manifestation-event consistency

For each episode, verify that:
- zero or one event has `is_manifestation_event=true`, unless multi-manifestation policy is explicitly enabled;
- the manifestation event occurs at or after the initiating event;
- `episodes.csv.manifestation_event_id` and `annotations.csv.manifestation_event_id` agree when present.

### 2.5 Propagation graph checks

Verify that:
- every propagation edge connects two events from the same episode;
- there is at least one directed path from the initiating event to the manifestation event when a manifestation event exists;
- the graph is acyclic unless a documented feedback-loop policy allows cycles;
- edge lags are non-negative unless a documented special case exists.

### 2.6 Asset and layer coherence

Verify that:
- event layer values are compatible with the linked asset layer or documented cross-layer behavior;
- the primary impacted asset exists and belongs to the episode;
- cross-layer cascades are plausible given the topology and dependency structure.

## 3. Observed-view and corruption checks

### 3.1 Latent truth versus observed view

Verify that the release preserves the intended distinction between latent truth and observed benchmark view.

Check that:
- latent-truth events remain represented in the canonical episode truth records;
- hidden events are marked consistently, such as through `is_observed=false` or the release’s equivalent representation;
- observed-view files do not leak hidden fields that should remain unavailable to benchmark users.

### 3.2 Missing-evidence checks

For episodes with missing-evidence settings:
- confirm the declared `missing_evidence_profile` matches what is actually hidden;
- confirm removed or masked artifacts are not accidentally left in visible paths;
- confirm enough evidence remains to justify the adjudicated label.

### 3.3 Delayed-evidence checks

For episodes with delayed evidence:
- confirm `observation_delay_sec` is non-negative;
- confirm delayed artifacts appear after the event occurrence time in the observed view;
- confirm the true `event_ts` is preserved even when observation time is shifted.

### 3.4 Contradictory-evidence checks

For episodes with contradictory evidence:
- confirm conflicting artifacts are grouped consistently;
- confirm `contradiction_flag` and any contradiction group fields are populated correctly;
- confirm the contradiction is meaningful rather than random noise;
- confirm the final adjudicated truth remains supportable despite the contradiction.

### 3.5 Observable evidence fraction

If `observable_evidence_fraction` is released, verify that it is computed consistently from the release policy and the actually visible causally relevant evidence.

## 4. Annotation quality checks

### 4.1 Annotation completeness

Verify that each released episode has a corresponding final annotation record with:
- an initiating event label;
- a primary root-cause code;
- adjudication status;
- annotator count;
- final confidence value.

### 4.2 Annotation agreement checks

Where multiple annotators were used, verify that disagreement resolution was recorded and that final labels reflect adjudication rather than an unresolved draft.

### 4.3 Low-confidence review rule

Require additional review for episodes with low confidence, especially when:
- the initiating event is ambiguous;
- multiple upstream contributors are plausible;
- contradictory evidence is severe;
- the propagation chain is largely inferred.

### 4.4 Notes and justification checks

For low-confidence or disputed episodes, confirm that free-text notes explain:
- why the chosen initiating event was preferred;
- what competing explanations existed;
- and how adjudication resolved the conflict.

## 5. Evidence artifact checks

### 5.1 File-path validity

Verify that every path listed in `evidence_index.csv` exists in the packaged release or is intentionally excluded by policy.

### 5.2 File-format validity

Verify that evidence files open in their declared format and that malformed or empty artifacts are excluded or flagged.

### 5.3 Episode and event linkage

Verify that each evidence artifact is linked to the correct `episode_id` and, when applicable, the correct `event_id`.

### 5.4 Time-bound artifact checks

For artifacts with `start_ts` and `end_ts`, verify that:
- `start_ts <= end_ts`;
- the interval overlaps the relevant episode window;
- the artifact timing is consistent with the claimed event linkage.

## 6. Split and leakage checks

### 6.1 Split integrity

Verify that train, validation, and test split files:
- reference only existing `episode_id` values;
- contain no duplicate episode assignments across splits;
- are mutually exclusive.

### 6.2 Leakage prevention

Before finalizing splits, review whether highly similar templates, near-duplicate corruption variants, or repeated pipeline instances have been separated appropriately to avoid benchmark leakage.

## 7. Documentation and metadata checks

### 7.1 README consistency

Verify that `README.md` matches the released files, task definitions, and current scope.

### 7.2 Dataset card consistency

Verify that `dataset_card.md` correctly describes:
- intended uses;
- out-of-scope uses;
- limitations;
- release composition;
- ethics and privacy considerations.

### 7.3 Citation and licensing metadata

Verify that:
- `CITATION.cff` includes authors, title, version, and repository or archive identifier;
- `LICENSE` is present and matches the intended redistribution policy;
- version identifiers are consistent across documentation.

## 8. Release decision rules

An episode should be excluded from a public release if any of the following holds:
- missing required identifiers;
- unresolved annotation disagreement;
- no defensible initiating event after adjudication;
- broken evidence references;
- corruption setting inconsistent with released files;
- leakage of hidden latent-truth information into the observed benchmark view.

A release should be blocked if a substantial number of episodes fail structural, semantic, or annotation checks.

## Recommended validation workflow

Use the following order:
1. run schema and CSV parsing checks;
2. run referential-integrity and uniqueness checks;
3. run timestamp and propagation-logic checks;
4. verify observed-view corruption settings;
5. review annotation consistency and low-confidence cases;
6. verify evidence artifact paths and formats;
7. verify split integrity and leakage constraints;
8. finalize documentation and metadata;
9. create a release manifest and archive.

## Suggested release artifacts

For each release, keep or publish:
- a validation report;
- a manifest of included files;
- checksums when appropriate;
- release version notes;
- known-issues notes if any minor limitations remain.

## Worked example

Suppose an episode labels an invalid credential rotation as the initiating event and the first ingestion failure as the manifestation event.

A valid release should confirm that:
- the initiating event exists in `events.csv`;
- it is the only event with `is_initiating_event=true` for that episode;
- `episodes.csv` and `annotations.csv` point to the same initiating event;
- a directed path exists from the credential-rotation event to the ingestion failure in `propagation_edges.csv`;
- any delayed audit artifact is marked consistently in the observed view;
- contradictory resource warnings are flagged without replacing the adjudicated truth.

## Repository user notes

Repository users should treat this file as the authoritative checklist for release validation. If an example notebook or experiment script assumes looser quality rules, this document takes precedence for what counts as a valid benchmark release.

If validation rules change across versions, record those changes in the release notes and update this file with a version-aware changelog.