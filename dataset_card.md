# Dataset Card: PipeRCA-Obs

## Overview

PipeRCA-Obs is a reusable benchmark for root-cause analysis in enterprise-style data pipelines under partial observability.

The dataset is organized around **failure episodes** rather than isolated alerts, single failed tasks, or individual log lines. Each episode is intended to capture:
- one adjudicated **initiating event**;
- an optional **manifestation event** where the incident first becomes externally visible;
- a **propagation chain** describing how the failure spreads;
- the **assets** involved in the episode;
- and the associated **evidence artifacts** available to benchmark users.

## Why this dataset exists

Many operational RCA resources are designed for service localization, alert triage, or root-cause entity ranking. PipeRCA-Obs is designed for a more specific and difficult benchmark question:

> Given a bounded failure episode and imperfect evidence, can a method identify the event that initiated the failure cascade, distinguish it from the later manifestation event, and reconstruct how the incident propagated across layers?

This benchmark is designed to support research on:
- initiating-event identification;
- root-cause ranking;
- propagation reconstruction;
- and robustness under partial observability.

## Primary unit of analysis

One sample in PipeRCA-Obs is one **failure episode**.

A failure episode is a bounded incident with:
- a start time and end time;
- one ground-truth initiating event;
- zero or one manifestation event;
- one or more impacted assets;
- one or more propagation links;
- and one or more evidence artifacts.

## Dataset composition

The benchmark design uses the following core tables:

- `data/episodes.csv`: one row per failure episode.
- `data/assets.csv`: one row per asset participating in an episode.
- `data/events.csv`: one row per timestamped event.
- `data/propagation_edges.csv`: one row per directed causal or propagation link.
- `data/evidence_index.csv`: one row per evidence artifact.
- `data/annotations.csv`: one row per adjudicated episode-level annotation.

The repository also includes:
- taxonomy files in `taxonomy/`;
- machine-readable schemas in `schema/`;
- task definitions in `tasks/`;
- and supporting documentation in `docs/`.

## Supported layers and evidence types

The benchmark is designed to include evidence across multiple operational layers, especially:
- data;
- compute;
- orchestration;
- security/access;
- and observability.

Supported evidence types may include:
- logs;
- metrics;
- traces;
- lineage artifacts;
- orchestration state records;
- security or audit events;
- configuration or deployment diffs;
- and alerts.

## Labels and annotation targets

The key benchmark labels are:
- **initiating event**: the earliest causally necessary event that starts the failure cascade;
- **manifestation event**: the first event where the incident becomes operationally visible;
- **primary root-cause code**: the benchmark taxonomy label attached to the initiating event;
- **propagation structure**: the directed event-level cascade linking the initiating event to downstream effects.

These labels are documented in:
- `docs/annotation_guidelines.md`;
- `docs/data_generation_protocol.md`;
- `docs/quality_checks.md`.

## Latent truth and observed view

PipeRCA-Obs distinguishes between two conceptual views:

1. **Latent truth view**: the full causal story as determined by dataset builders.
2. **Observed view**: the evidence actually visible to a benchmarked diagnostic method.

This distinction exists because the benchmark is intended to support diagnosis under imperfect observability. Some released views may hide, delay, or contradict parts of the underlying incident evidence while preserving the same adjudicated ground truth.

## Intended uses

Appropriate uses include:
- benchmarking initiating-event identification methods;
- evaluating temporal and graph-based RCA systems;
- comparing multimodal or cross-layer diagnosis approaches;
- testing robustness to missing, delayed, or contradictory evidence;
- building teaching examples for incident analysis and benchmark design.

## Out-of-scope or discouraged uses

This benchmark is **not** intended to:
- provide production incident response guidance for a live enterprise environment;
- serve as a complete model of every real-world pipeline architecture;
- support personnel evaluation or operational blame assignment;
- justify automated enforcement decisions without human review.

## Data source strategy

For the first public release, the preferred strategy is a **synthetic** or **hybrid** benchmark release rather than a raw enterprise incident dump.

This choice is intended to:
- improve legal shareability;
- reduce exposure of sensitive infrastructure details;
- preserve strong control over ground-truth labels;
- and make validation and redistribution easier.

## Known limitations

Users should understand the following limitations:

- Early releases may be synthetic or hybrid rather than fully derived from production enterprise incidents.
- Some propagation edges may be partially inferred rather than directly observed.
- The benchmark simplifies complex operational reality into normalized schemas and controlled vocabularies.
- Observability corruption settings are abstractions of real incident conditions, not perfect replicas of every enterprise environment.
- Performance on this dataset should not be interpreted as proof of safe deployment in production diagnosis systems.

## Privacy, safety, and ethics considerations

PipeRCA-Obs is intended to avoid unnecessary exposure of sensitive operational details in its public form.

Repository maintainers should:
- avoid publishing secrets, credentials, internal hostnames, or sensitive identifiers;
- avoid uploading raw enterprise evidence that cannot be legally redistributed;
- document any synthetic or hybrid generation choices clearly;
- state the limits of the benchmark when communicating results.

## Distribution and licensing

The dataset should be distributed under a clearly stated repository license and release version.

Before a formal public release:
- add the selected license to `LICENSE`;
- add citation metadata to `CITATION.cff`;
- attach a version number to the release;
- and archive the release if a DOI-backed record is desired.

## Maintenance and versioning

Suggested release practice:
- version every public release;
- keep changelogs for schema or label changes;
- document any new observability settings or task definitions;
- avoid silently modifying prior releases.

## Recommended citation

Use the repository citation metadata in `CITATION.cff` once the public release metadata is finalized.

## Contact and contributions

Contributors should use the repository documentation as the source of truth for:
- benchmark structure in `README.md`;
- annotation policy in `docs/annotation_guidelines.md`;
- generation policy in `docs/data_generation_protocol.md`;
- validation policy in `docs/quality_checks.md`.

If community contributions are accepted later, maintainers should define contribution rules, issue templates, and release-governance expectations in the repository root.