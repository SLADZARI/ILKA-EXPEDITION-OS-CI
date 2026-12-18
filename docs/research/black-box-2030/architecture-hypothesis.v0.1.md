---
artifactId: ilka.hypothesis.black-box-2030.architecture
version: "0.1"
status: DRAFT
authorityType: REFERENCE
updated: 2026-12-18
---

# Architecture hypothesis

```text
   Yacht equipment (existing, independent)
          |
  suitable isolated gateway → read-only telemetry boundary
          |                         |
  protected DC supply            Marine Dock
          |                         |
          +---------------- BLACK BOX Core
                              | GNSS / LoRa / SSD / battery
                              | local data + offline AI
                              + display / tactile controls
```

This diagram expresses targets, not a wiring specification. No direct wiring to safety-critical systems in v0.1. Use a suitable professionally installed gateway with documented compatibility, electrical isolation, protection and permission boundary. Application-level read-only alone is insufficient; confirm gateway configuration and monitor traffic with an authorized technician. Do not write to NMEA network or rely on BLACK BOX for navigation, alerts or vessel control. Captain retains final safety authority, Product Captain has none.

## Candidate platforms and interfaces
| Candidate | Use | Constraint |
|---|---|---|
| [NMEA2000](https://www.nmea.org/nmea-2000.html) | vessel telemetry interface | approved gateway, compatible PGNs, no raw transmit |
| [Signal K](https://signalk.org/installation/) / [OpenCPN](https://www.opencpn.org/OpenCPN/info/about.html) / OpenPlotter | local telemetry / supplemental charts | source provenance, offline testing, charts/licensing; not primary navigation |
| [Victron GX/VenusOS](https://www.victronenergy.com/live/ve.can:nmea-2000:start) | energy telemetry | available signals vary by installation, no control |
| [HALPI2](https://docs.hatlabs.fi/halpi2/) ([shop](https://shop.hatlabs.fi/products/halpi2-computer)) | CM5-based marine compute; 10–32 V, historical ~€652 | supercaps are not autonomous battery; verify variant |
| [MacArthur HAT](https://macarthur-hat-documentation.readthedocs.io/en/latest/nmea2000.html) | Raspberry Pi marine interface | non-isolated NMEA2000 interface described; not default for required isolation |
| [Actisense W2K-1](https://actisense.com/knowledge-base/nmea-2000/w2k-1-nmea-2000-to-wifi-gateway/nmea-2000-actisense-output-format/) | telemetry gateway | historical ~€237–278; confirm exact device/read-only behavior |
| [Yacht Devices gateway](https://yachtdevices.eu/nmea-2000-wi-fi-gateway/) | alternative telemetry gateway | verify configuration and protocol |
| [Meshtastic](https://github.com/meshtastic/firmware) | supplemental local text/position | jurisdiction, airtime and no guaranteed coverage |

See [NMEA power guidance](https://docs.hatlabs.fi/nmea2000/powering_devices/). Selecting a marine gateway, power integration and protection requires actual vessel drawings, device compatibility and marine-electrical review.

## Core hardware targets — not specifications of a marketed device
5–7 inch sunlight-readable display, tactile navigation, replaceable compute module, 8–16 GB RAM, 1–2 TB SSD, independent 40–60 Wh battery, GNSS, low-power mesh module, USB-C; rugged housing, IP67 goal subject to testing, salt/corrosion and condensation tests, safe charging and thermal behavior. Reserve dedicated independent light, navigation, emergency communications and repair instruments. No certification claim.

## Software layering (candidate)
Linux; local telemetry adapter with source identity and timestamp, offline store (append-only observations with retention/export), deterministic calculation engine, presentation dashboard, offline document retrieval plus local AI for explanation. ML has no authority over navigation or operations. No autonomous transmitting or writes to boat equipment. Separate low-power GNSS/mesh from full AI workload; no mandatory WAN. Local document index, offline maps with licenses and versioning, manuals/diagrams specific to equipment, user-controlled encrypted backups and access. Capture data origin/units/age/quality. Incomplete data => unknown; no fabricated value.

Candidate observation fields: observation_id, source_id, observed_at, received_at, quantity, unit, value, quality, mode. These are exploratory, not ILKA schema. Repeated observation can be deduplicated by source/id; stale timestamps and conflicting sources remain visible. Manual entries and corrections attributable and appended. No ILKA domain commands, events, queue, API or credentials proposed. Possible bridge only after explicit ADR and permissions review.

## Dashboard demo — synthetic values
Speed 6.4 kn; course 247°; depth 18.7 m; wind 14.2 kn; battery 82%; water 216 L / 72%; fuel 128 L / 64%; solar +420 W; load 185 W; core reserve 100%. These are fabricated UI illustrations, not vessel readings. UI should mark live/demo, last update and source; prevent confusion.

## Energy model (planning aid, not safety decision)
Inputs: capacity_Wh, state_of_charge_percent, reserve_percent (default 20), discharge_efficiency (example 0.9), average_load_W, panel_W, peak_sun_hours_per_day, solar_derating (example 0.7).
- Available Wh = max(0, capacity × (SoC - reserve)/100 × efficiency).
- Daily demand Wh = average load W × 24 h.
- Daily production Wh = panel W × peak sun hours × derating.
- No-generation runtime h = available Wh / average load W if positive.
- If demand > production, approximate days = available Wh / (demand - production).
- Otherwise mark modeled nonnegative energy balance, not indefinite runtime; night, weather, battery charge acceptance and peaks can still cause interruption.
- Missing/invalid values => unknown; zero load => not applicable, not "infinite safe".
Example independent core 50 Wh gross × 0.8 available fraction × 0.9 = 36 Wh; at 5 W ~7.2 h, at 10 W ~3.6 h; model only. Solar 110 W × 3 h × 0.7 = 231 Wh/day; no guarantee. Do not mix rate (W), energy (Wh) and battery mAh without voltage. Meter the whole stack at input in realistic duty cycles. Account separately for yacht service bank vs core battery.
