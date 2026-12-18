---
artifactId: ilka.proposal.black-box-2030.discovery
version: "0.1"
status: DRAFT
authorityType: REFERENCE
updated: 2026-12-18
---
# Change proposal — discovery only

**Decision requested (not made):** whether to initiate a bounded discovery Result for BLACK BOX 2030 Marine Edition as an adjacent ILKA expedition instrument. Proposed next output: bench demonstrator with synthetic/recorded telemetry, real offline retrieval, measured energy and source-backed BOM. No live yacht wiring/control or runtime modifications.

## Why
A yacht is a useful stress test of degraded infrastructure; autonomous tools may support maintenance, navigation awareness and communications. Existing ILKA protects a team product process and Captain authority. Marine hardware should remain a separate failure domain and not redefine that baseline.

## Scope / authority
- Input: [reference research](README.md), [vision](vision-scope.v0.1.md), [architecture](architecture-hypothesis.v0.1.md), [validation](validation-plan.v0.1.md).
- Existing authority unchanged: PROJECT_INSTRUCTIONS, accepted ADRs, schemas, engine and app/runtime.
- No changes to canonical commands/events, roles, permissions, stage transitions, existing offline queue, release or gates. No new approved document type. No data migration.
- No approved owner, delivery date, budget or project-stage change assigned. No purchase authorized.
- Potential choices after discovery: stand-alone portable tool only / portable core + read-only dock / later separate ILKA interoperability proposal / defer.

## Definition of discovery completion
Evidence in bb_val_01–07 with simulated/bench input where applicable, actual measured consumption, current quotes, recorded failure modes, and recommendation of proceed/rework/stop. Environmental and on-vessel tests remain future work. Owner acceptance required; acceptance of research storage is not acceptance of an architecture.

## Open owner questions
Primary value: maintenance/energy, communications, offline knowledge, or all with explicit priorities? Existing yacht equipment and documented interfaces? Budget/weight/operating time? Standalone product or ILKA expedition equipment? Authorized roles and data boundaries? No guesses made about actual yacht.

## Contribution & history
2026-12-18 v0.1: captured user-initiated research and product direction, AI synthesized supporting research and candidate requirements. Review requested; no decision or implementation approval. Supersedes: none. Future edits create versioned lineage; source evidence and decisions distinct.
