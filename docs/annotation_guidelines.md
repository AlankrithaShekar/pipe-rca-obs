# Annotation Guidelines

## Purpose and scope

These guidelines define how to annotate failure episodes in the benchmark for initiating-event root-cause analysis in enterprise-style data pipelines under partial observability.

The goal of annotation is to identify:
- the **initiating event** that starts the failure cascade,
- the **manifestation event** where the incident first becomes operationally visible,
- the **propagation chain** connecting the initiating event to downstream effects,
- the **primary root-cause code** from the benchmark taxonomy,
- and any **missing, delayed, or contradictory evidence conditions** that affect what a diagnostic system is allowed to observe.

These guidelines apply to labels written into the benchmark tables, especially:
- `events.csv`
- `propagation_edges.csv`
- `evidence_index.csv`
- `annotations.csv`

## Unit of annotation

The primary unit of annotation is one **failure episode**.

A failure episode is a bounded incident with:
- a start time and end time,
- one adjudicated initiating event,
- one adjudicated manifestation event,
- zero or more propagation steps,
- one primary root-cause code,
- and one or more associated evidence artifacts.

Annotators should evaluate the episode as a whole before assigning event-level labels.

## Core principle

Annotate the **first causally relevant event that initiates the failure cascade**, not the first alert and not the first downstream task failure.

In other words:
- do **not** label the first visible symptom unless it is also the earliest causally necessary event,
- do **not** confuse a downstream failure with the event that made that failure inevitable,
- and do **not** assume the noisiest signal is the initiating event.

## Key label definitions

### Initiating event

The initiating event is the earliest event in the episode that is both:
1. causally important to the failure cascade, and
2. necessary enough that removing it would plausibly prevent the incident or substantially change its outcome.

Examples of plausible initiating events:
- a schema-breaking upstream change,
- an incorrect permission or credential rotation,
- a deployment that changes task behavior,
- a scheduler misconfiguration,
- a backfill that overloads downstream compute,
- a policy update that blocks data access.

### Manifestation event

The manifestation event is the point where the incident first becomes externally or operationally visible.

Examples:
- pipeline task failure,
- SLA breach alert,
- data-quality monitor breach,
- downstream read failure,
- abnormal retry storm,
- dashboard freshness alert.

The manifestation event may differ from the initiating event.

### Propagation chain

The propagation chain is the ordered set of causal links by which the initiating event contributes to downstream events in the episode.

Each propagation link should be represented in `propagation_edges.csv`.

### Primary root-cause code

The primary root-cause code is the main benchmark taxonomy label assigned to the episode after considering all evidence and adjudication.

Examples include categories such as:
- schema change,
- permission/access change,
- orchestration misconfiguration,
- compute resource exhaustion,
- deployment/configuration change,
- data-quality corruption.

## Step-by-step annotation procedure

Annotators should follow this sequence for each episode.

### Step 1: review the full episode context

Read the episode summary and inspect the relevant evidence listed in `evidence_index.csv`.

At minimum, review:
- the episode time window,
- affected assets,
- major timestamped events,
- available logs, metrics, traces, lineage records, audit records, and alerts,
- and any scenario notes if the episode is synthetic or hybrid.

### Step 2: identify candidate events

From `events.csv`, mark the candidate events that could plausibly explain the cascade.

Candidate events typically include:
- changes,
- failures,
- policy actions,
- deployments,
- scheduler state changes,
- and abnormal data or runtime conditions.

### Step 3: assign the initiating event

Choose an event as the initiating event only if it satisfies **all three** conditions:

1. It precedes the main failure manifestation.
2. Removing it would plausibly prevent the cascade.
3. It is the earliest such event supported by available evidence.

If multiple events are simultaneous:
- prefer the event with stronger causal necessity,
- if still tied, mark one as initiating and describe co-occurring contributors in notes,
- and record uncertainty through `confidence_score` and adjudication notes.

### Step 4: assign the manifestation event

Select the event where the incident first becomes visible to operators, downstream consumers, or automated monitors.

This is often:
- the first failed task,
- the first user-visible read failure,
- the first SLA breach,
- or the first alert that reflects the incident.

### Step 5: annotate propagation links

Create a propagation edge only when at least one of the following is true:
- explicit evidence links the two events,
- temporal ordering plus dependency structure strongly supports the link,
- the synthetic or hybrid scenario generator defines the link.

If the link is weak but still useful:
- keep the edge,
- lower `confidence_score`,
- set `evidence_basis=inferred`,
- and explain the uncertainty in notes.

### Step 6: assign root-cause code

Assign the episode’s primary root-cause code using the benchmark taxonomy.

Choose the code that best describes the initiating event, not merely the most visible downstream symptom.

### Step 7: annotate observability conditions

Determine whether evidence is fully visible or altered by benchmark observability settings.

Record missing, delayed, and contradictory evidence according to the rules below.

### Step 8: record confidence and adjudication status

All key labels should include a confidence estimate and final adjudication status where applicable.

## Decision rules for hard cases

### When the first visible failure is not the initiating event

Do not choose the first visible failure unless it is also the earliest causally necessary event.

Example:
- a bad credential rotation occurs at 01:00,
- the ingestion job fails at 02:00,
- an SLA alert fires at 02:15.

In this case:
- initiating event = bad credential rotation,
- manifestation event = ingestion job failure or SLA breach, depending on the benchmark rule for first visible manifestation,
- alert = later symptom.

### When multiple upstream contributors exist

If multiple earlier events contribute to the incident:
- choose the earliest causally necessary initiating event,
- record additional contributing events in notes,
- and represent major causal relationships through propagation edges.

### When causality is ambiguous

If evidence supports multiple explanations and no single initiating event is clearly dominant:
- choose the most strongly supported initiating event,
- reduce confidence,
- record competing explanations in notes,
- and escalate for adjudication if confidence falls below the review threshold.

## Missing evidence

If an event exists in latent truth but its evidence is hidden from the observed benchmark view:
- keep the event in the dataset,
- set `is_observed=false`,
- omit visible raw evidence or point to a masked artifact,
- and record the episode profile in `missing_evidence_profile`.

Annotators should not delete latent-truth events simply because the benchmarked model is not allowed to observe them.

## Delayed evidence

If evidence arrives after the event occurred:
- keep the true `event_ts`,
- set `observation_delay_sec` to the delay,
- record the episode profile in `delayed_evidence_profile`,
- and preserve the distinction between occurrence time and observation time.

## Contradictory evidence

Use contradiction when an artifact suggests a competing explanation rejected by adjudicated truth.

Examples:
- an alert points to a warehouse outage, but the initiating event was an upstream permission change;
- a resource alert appears causal, but it was itself triggered by a bad backfill.

Guidelines:
- set `contradiction_flag=true` on conflicting items,
- assign a shared `contradiction_group_id`,
- explain the conflict in notes,
- and ensure that contradictory artifacts remain available in the observed view when the benchmark condition requires them.

## Confidence rubric

| score range | meaning |
|---|---|
| 0.90-1.00 | directly supported by strong evidence or generator truth |
| 0.75-0.89 | strongly supported, minor ambiguity |
| 0.50-0.74 | plausible but partly inferred |
| below 0.50 | weak, should usually be reviewed |

## Inter-annotator workflow

Recommended process:
1. annotator A labels independently;
2. annotator B labels independently;
3. disagreements are compared field by field;
4. unresolved disagreements are adjudicated by a reviewer;
5. final decisions are written to `annotations.csv`.

Record agreement for:
- initiating event,
- manifestation event,
- root-cause code,
- propagation chain length,
- and observability-condition labels.

## Worked example

### Example episode

A secret rotation job updates a warehouse credential at 01:00.
The new credential is invalid for a downstream ingestion service.
At 02:00 the ingestion task begins failing with permission-denied errors.
At 02:20 a freshness SLA alert fires for a downstream dashboard table.
At 02:40 an on-call engineer sees a resource warning caused by repeated retries.

### Correct annotation

- **Initiating event:** invalid credential rotation at 01:00
- **Manifestation event:** first ingestion task failure at 02:00
- **Primary root-cause code:** permission/access change
- **Propagation chain:** invalid credential rotation → ingestion permission-denied failures → repeated retries → freshness SLA breach
- **Contradictory evidence:** resource warning may look causal but is downstream of the permission issue

### Why this matters

The first noisy symptom is not always the root cause.
Annotators should prefer the earliest causally necessary event over the first alert or most visible downstream effect.

## Quality expectations

Before final release, annotation should be checked for:
- valid references between episode, event, and evidence identifiers,
- consistency between `annotations.csv` and `events.csv`,
- non-empty justification notes for low-confidence or contradictory cases,
- and internal consistency between latent truth and observed-view settings.

## Notes for repository users

These guidelines are intended for:
- dataset builders,
- annotators,
- adjudicators,
- and benchmark users who need to understand how labels were assigned.

If the repository later introduces versioned annotation policies, this document should be updated with a changelog and explicit version tag.
