---
artifactId: ilka.hypothesis.black-box-2030.validation
version: "0.1"
status: DRAFT
authorityType: REFERENCE
updated: 2026-12-18
---
# Proposed validation plan

No hardware, sea trials, integration or procurement acceptance has been performed.

| ID | Test | Proposed acceptance | Dependency |
|---|---|---|---|
| bb_val_01 | Offline start, search and journal | No WAN; local docs and source dates available; log survives reboot | Portable demo |
| bb_val_02 | Energy meter | Record idle, screen, GNSS, LoRa and LLM duty cycle W/Wh; compare model to measured run | Hardware + input meter |
| bb_val_03 | Dock disconnect | Local operation continues from separate battery; yacht telemetry stops and visibly becomes stale | Bench dock |
| bb_val_04 | Telemetry simulator | Input fixtures map units and timestamp correctly; missing/outdated data marked unknown/stale; demo visually distinct | No live yacht |
| bb_val_05 | Network separation | Authorized bench monitoring shows no control writes; verify gateway documented configuration and isolation with specialist | Gateway review |
| bb_val_06 | Failure/recovery | Power loss, corrupt store and restart; recover backup without duplicate observations; clear status | Bench |
| bb_val_07 | Offline AI | Answers with manual references or says unknown; no commands; misleading answer cases tested | Local docs |
| bb_val_08 | Mesh | Legal regional profile; actual loss/delivery and power measured; no emergency-role claim | Region/permission |
| bb_val_09 | Environmental | Salt, ingress, shock, sunlight, temperature/condensation and battery charging evaluated by qualified tests | Mechanical prototype |
| bb_val_10 | Live vessel | Captain consent, specialist review, independent installed safety systems; no physical integration until earlier gates pass | Separate approved scope |

## Sequence (not approved WeeklyOS gates)
1. Recheck sources, inventory yacht hardware/data gateways and permissions; clarify user priorities.
2. Build bench/mock telemetry prototype using available serial components; do not wait on crowdfunding.
3. Meter and validate offline continuity and data quality; compare alternatives, total EU landed cost and repairability.
4. Only after approval, design dock and review maritime electrical/radio suitability and threat model.
5. Controlled onboard read-only acceptance with Captain and qualified installer; no safety certification implied.
6. If needed, separately propose ILKA interoperability with explicit data ownership, offline conflict model and decision/ADR.

## Evidence expected for a future Result
Pinned commit, source links/date, BOM/availability evidence, actual Wh logs, fixture data, test reports, documented limitations and owner acceptance. Explicit fail/blocked state rather than treating estimates as pass. No code change in this packet.
