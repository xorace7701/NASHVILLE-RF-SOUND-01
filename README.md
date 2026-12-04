# Nashville Basin 915 MHz Boundary-Layer Weather Sounding Array

**Document ID:** `NASHVILLE-RF-SOUND-01` (Revision 2.1 — December 4, 2026)  
**Concept Originator:** William Bruce Baggett (South Nashville, TN)  
**License:** Creative Commons Attribution 4.0 International (`CC-BY-4.0`)

---

## Overview

`NASHVILLE-RF-SOUND-01` is an open community concept proposal outlining how passive **915 MHz MeshCore** signal-to-noise ratio changes ($\Delta	ext{SNR}$) across ridge-to-basin paths—paired with inexpensive barometric pressure ($dP/dt$) and dewpoint sensors—can function as an off-grid, early-warning boundary-layer weather sounding grid for Middle Tennessee.

By combining established atmospheric refractivity physics with decentralized mesh hardware, a lightweight 5-to-7 node pilot array encircling the Nashville Basin and Highland Rim can detect warm-front capping inversions and approaching severe weather precursors hours before precipitation appears on conventional radar.

---

## Repository Contents

* **`NASHVILLE-RF-SOUND-01-v2.1.pdf`** — Complete 4-page concept proposal detailing the meteorological gap in the Nashville Basin, the November 30 – December 4, 2026 empirical field observation log, the 5-to-7 node pilot array architecture, and the three-sensor fusion false-alarm elimination protocol.
* **`NASHVILLE-RF-SOUND-01-FAQ-Talking-Points.pdf`** — Companion quick-reference guide covering the underlying atmospheric refractivity physics (Smith–Weintraub equation, opportunistic RF weather sensing), MeshCore deterministic routing, MQTT verification rules, and community participation guidelines.
* **`README.md`** — Repository overview, verification references, attribution notice, and Creative Commons (`CC-BY-4.0`) license terms.

---

## Verification & Reference Archives

All physical observations documented in `NASHVILLE-RF-SOUND-01 v2.1` are cross-referenced against public meteorological records and collective community RF telemetry from **November 30 – December 4, 2026**:

* **Collective RF Propagation Logs:** Middle Tennessee 915 MHz RF gateway uploads archived on `mqtt.nashme.sh:1883` (`msh/US/TN/Middle/#`), including the South Nashville (`~86 ft AGL`) RF-receive / publish-only reference station.
* **Surface & Upper-Air Weather Records:** Public National Weather Service surface observations for Nashville International Airport (`KBNA`) and upper-air radiosonde soundings from NWS Nashville (`OHX`, Old Hickory, TN).

---

## Open Participation & Attribution

The originator is a newcomer to the 915 MHz mesh hobby who joined to participate in its early growth and recognized a practical public-safety opportunity during the December 1–4, 2026 tropospheric ducting event. He is not seeking commercial ownership or organizational leadership—simply to contribute his South Nashville basin-floor station as a participating node alongside any repeater operators, hardware builders, clubs, universities, or emergency agencies interested in testing or expanding the grid.

### Suggested Attribution

If you adopt, test, adapt, or build upon this concept, please include the following credit:

> *"Nashville Basin 915 MHz Boundary-Layer Weather Sounding Concept (NASHVILLE-RF-SOUND-01), originally proposed and field-observed by William Bruce Baggett, South Nashville, TN (December 2026)."*

---

## License: Creative Commons Attribution 4.0 International (CC-BY-4.0)

This work is licensed under the **Creative Commons Attribution 4.0 International License (`CC-BY-4.0`)**.

Under this license, you are free to:
* **Share** — copy and redistribute the material in any medium or format for any purpose, even commercially.
* **Adapt** — remix, transform, and build upon the material for any purpose, even commercially.

Under the following terms:
* **Attribution** — You must give appropriate credit to **William Bruce Baggett** (`NASHVILLE-RF-SOUND-01`), provide a link to the license, and indicate if changes were made. You may do so in any reasonable manner, but not in any way that suggests the licensor endorses you or your use.
* **No Additional Restrictions** — You may not apply legal terms or technological measures that legally restrict others from doing anything the license permits.

Full license text: Creative Commons Attribution 4.0 International (`https://creativecommons.org/licenses/by/4.0/legalcode`).
