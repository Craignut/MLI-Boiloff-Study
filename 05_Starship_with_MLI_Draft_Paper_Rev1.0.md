# Ship Station — Starship with MLI
**Kármán's Corner — Draft Paper** | **Rev 1.1** | *Craig, engineer*  
**Rev 1.1 (14 Dec 2026):** Title changed from "Starship with MLI" to "Ship Station — Starship with MLI" per Craig Hoenderop's labelling rule. Former line 18 (now line 19): MLI blanket mass ~1.32 t (Booster Station Rev 1.1) → 0.71 t (Ship, 950 m² × 0.745 kg/m², `DERIVED`, current baseline); passive boil-off 0.89 tonnes/day (Booster Station) → 0.60 tonnes/day (Ship, `DERIVED`, Nov 2026 paper best passive case, 1.95 kW); split 76.0% LOX / 24.0% LCH4 and 1,098.6 L/day (derived from 0.89) → 465.7 kg/day LOX (408.2 L) + 134.3 kg/day LCH4 (318.2 L) = 726.4 L/day (split by the Ship's volume-derived load mass, `ASSUMED`, as in local mli-boiloff-repo file 05 Rev 1.4). Former line 36 (now line 37): "A 1.32-tonne MLI blanket" → "A 0.71-tonne MLI blanket". Other 0.89-derived figures elsewhere in this file were not changed in this revision.  
*No item in this design is locked without Craig Hoenderop's explicit sign-off.*

---

### 1. What a Litre of Propellant Costs in Orbit
SpaceX has not published a commercial $/kg price for Starship, so the cleanest 2026 benchmark is Voyager Technologies' SEC 10-K disclosure (`PUBLISHED`, 10 Mar 2026): **US$90.0M** all-up for one dedicated Starship launch, vehicle capital included.

Dividing that cost across every litre loaded on the pad into a Starship V3 Ship — **1,040,800 L** LOX and **811,400 L** fuel (`PUBLISHED` / `DERIVED`, main + header tanks) — gives two clear baselines (`ASSUMED` launch amortization, `DERIVED` per-litre rates):

- **Scenario A (two-cycle reuse, $45M/hit):** LOX **$43/L** ($43.24/L) · LH2/fuel **$55/L** ($55.46/L)
- **Scenario B (single-cycle, $90M/hit, zero reuse credit):** LOX **$86/L** ($86.47/L) · LH2/fuel **$111/L** ($110.92/L)

Every litre that boils off in orbit is paid for at those rates.

### 2. What Passive Boil-Off Costs Even With MLI
For the Ship Station, the Nov 2026 paper's best passive case with MLI (1 W/m² residual, `ASSUMED` from published tests, plus a 1 kW attachment leak = 1.95 kW), a 30-layer (25 mm) MLI blanket of 0.71 t (950 m² × 0.745 kg/m², `DERIVED`, current baseline), holds passive methalox boil-off to **0.60 tonnes/day** (`DERIVED`). Split by the Ship's volume-derived load (1,187.6 t LOX / 342.4 t LCH4, file 01; split by load mass, `ASSUMED`, same method as files 02/04), that is 465.7 kg/day LOX (408.2 L) + 134.3 kg/day LCH4 (318.2 L) = **726.4 L/day**.

At the per-litre rates above, even that insulated baseline burns (`DERIVED`):
- **Scenario A ($45M/hit):** **$53,305/day** · **$19.5M/year** ($19.46M)
- **Scenario B ($90M/hit):** **$107,116/day** · **$39.1M/year** ($39.10M)

### 3. The Never-Fills Result
Without MLI, bare stainless steel loses **26.7–39.0 tonnes/day** (`DERIVED`) — roughly 30–40× worse than the insulated baseline.

- **At NASA's 6-day tanker cadence (`PUBLISHED`, OIG `IG-26-004`):** A bare-steel depot **never fills**. Boil-off outruns inflow at 1.60×–2.34× for 100 t tankers (and still 1.07×–1.56× at 150 t).
- **At an aggressive 2-day cadence:**
  - **With MLI (0.89 t/day):** **17 tanker visits** fill a 1,600 t Ship, losing **~28 tonnes** (28.5 t over 32 days; or ~85 t over 96 days at a 6-day cadence).
  - **Without MLI (bare steel):** **34–70 tanker visits**, boiling off **1,762–5,382 tonnes** just to fill one Ship.

### 4. Stated Assumption
SpaceX's published Starship specifications and NASA OIG `IG-26-004` (Mar 2026) are **silent on MLI** (`PUBLISHED` gap). However, NASA Marshall Space Flight Center confirmed on 22 Nov 2024 (`PUBLISHED`) that its HI-TTeMP thermal lab is testing prototype tank insulation materials for SpaceX's orbital propellant storage depot and Starship HLS, without publicly naming MLI or foam. That supports the engineering inference (`ASSUMED`) that high-performance tank insulation — MLI or equivalent — is part of any viable depot design.

### 5. Conclusion
A 0.71-tonne MLI blanket weighs less than a single Starlink V3 satellite, yet without it a Starship orbital depot bleeds propellant faster than tankers can deliver it. **MLI is not optional — it is the difference between a depot that fills and one that never does.**

---
*Revision history: Rev 1.0 (13 Dec 2026) — Initial draft for Kármán's Corner. Not published. Rev 1.1 (14 Dec 2026) — See revision line at top.*
