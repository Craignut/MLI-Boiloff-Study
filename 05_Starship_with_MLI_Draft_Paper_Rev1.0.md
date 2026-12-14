# Ship Station — Starship with MLI
**Kármán's Corner — Draft Paper** | **Rev 1.3** | *Craig, engineer*  
**Rev 1.3 (14 Dec 2026):** Ship Station load moved to the REPORTED Block 2 current baseline per Craig Hoenderop: 1,530.0 t volume-derived load → 1,500 t load (1,170 t LOX + 330 t LCH4, REPORTED, Block 2). Visit counts, losses and costs computed on 1,530.0 t were not recomputed.  
**Rev 1.2 (14 Dec 2026):** Remaining Booster Station and labelling leftovers corrected to Ship Station values from local mli-boiloff-repo file 05 Rev 1.4 (line numbers below are after this revision line was added). Lines 14–15: fuel label "LH2/fuel" → "LCH4 fuel" (the Ship burns methane, not hydrogen; prices unchanged). Line 23: Scenario A $53,305/day · $19.5M/year ($19.46M) (Booster Station, 0.89 t/day) → $35,052/day · $12.8M/year ($12.79M) (Ship, 726.4 L/day, `DERIVED`). Line 24: Scenario B $107,116/day · $39.1M/year ($39.10M) (Booster Station) → $70,422/day · $25.7M/year ($25.70M) (Ship, `DERIVED`). Line 27: "roughly 30–40× worse than the insulated baseline" (measured against 0.89) → "roughly 45–65× worse than the Ship's 0.60 t/day insulated baseline"; bare 26.7–39.0 t/day unchanged. Line 29: "At NASA's 6-day tanker cadence (`PUBLISHED`, OIG `IG-26-004`)" → "At a 6-day tanker cadence (SpaceX's target as described by NASA OIG `IG-26-004`; `REPORTED`, not a SpaceX statement and not demonstrated)"; ratios unchanged. Line 31: With MLI 0.89 t/day, 17 tanker visits, 1,600 t Ship, ~28 t (28.5 t over 32 days; ~85 t over 96 days) → 0.60 t/day, 16 tanker visits, 1,530.0 t volume-derived load, ~18 t (18.0 t over 30 days; ~54 t over 90 days and 16 visits at a 6-day cadence). Line 32: Without MLI 34–70 tanker visits, 1,762–5,382 t (1,600 t basis) → 32–66 tanker visits, 1,655–5,070 t (1,530.0 t basis).  
**Rev 1.1 (14 Dec 2026):** Title changed from "Starship with MLI" to "Ship Station — Starship with MLI" per Craig Hoenderop's labelling rule. Former line 18 (now line 19): MLI blanket mass ~1.32 t (Booster Station Rev 1.1) → 0.71 t (Ship, 950 m² × 0.745 kg/m², `DERIVED`, current baseline); passive boil-off 0.89 tonnes/day (Booster Station) → 0.60 tonnes/day (Ship, `DERIVED`, Nov 2026 paper best passive case, 1.95 kW); split 76.0% LOX / 24.0% LCH4 and 1,098.6 L/day (derived from 0.89) → 465.7 kg/day LOX (408.2 L) + 134.3 kg/day LCH4 (318.2 L) = 726.4 L/day (split by the Ship's volume-derived load mass, `ASSUMED`, as in local mli-boiloff-repo file 05 Rev 1.4). Former line 36 (now line 37): "A 1.32-tonne MLI blanket" → "A 0.71-tonne MLI blanket". Other 0.89-derived figures elsewhere in this file were not changed in this revision.  
*No item in this design is locked without Craig Hoenderop's explicit sign-off.*

---

### 1. What a Litre of Propellant Costs in Orbit
SpaceX has not published a commercial $/kg price for Starship, so the cleanest 2026 benchmark is Voyager Technologies' SEC 10-K disclosure (`PUBLISHED`, 10 Mar 2026): **US$90.0M** all-up for one dedicated Starship launch, vehicle capital included.

Dividing that cost across every litre loaded on the pad into a Starship V3 Ship — **1,040,800 L** LOX and **811,400 L** fuel (`PUBLISHED` / `DERIVED`, main + header tanks) — gives two clear baselines (`ASSUMED` launch amortization, `DERIVED` per-litre rates):

- **Scenario A (two-cycle reuse, $45M/hit):** LOX **$43/L** ($43.24/L) · LCH4 fuel **$55/L** ($55.46/L)
- **Scenario B (single-cycle, $90M/hit, zero reuse credit):** LOX **$86/L** ($86.47/L) · LCH4 fuel **$111/L** ($110.92/L)

Every litre that boils off in orbit is paid for at those rates.

### 2. What Passive Boil-Off Costs Even With MLI
For the Ship Station, the Nov 2026 paper's best passive case with MLI (1 W/m² residual, `ASSUMED` from published tests, plus a 1 kW attachment leak = 1.95 kW), a 30-layer (25 mm) MLI blanket of 0.71 t (950 m² × 0.745 kg/m², `DERIVED`, current baseline), holds passive methalox boil-off to **0.60 tonnes/day** (`DERIVED`). Split by the Ship's volume-derived load (1,187.6 t LOX / 342.4 t LCH4, file 01; split by load mass, `ASSUMED`, same method as files 02/04), that is 465.7 kg/day LOX (408.2 L) + 134.3 kg/day LCH4 (318.2 L) = **726.4 L/day**.

At the per-litre rates above, even that insulated baseline burns (`DERIVED`):
- **Scenario A ($45M/hit):** **$35,052/day** · **$12.8M/year** ($12.79M)
- **Scenario B ($90M/hit):** **$70,422/day** · **$25.7M/year** ($25.70M)

### 3. The Never-Fills Result
Without MLI, bare stainless steel loses **26.7–39.0 tonnes/day** (`DERIVED`) — roughly 45–65× worse than the Ship's 0.60 t/day insulated baseline.

- **At a 6-day tanker cadence (SpaceX's target as described by NASA OIG `IG-26-004`; `REPORTED`, not a SpaceX statement and not demonstrated):** A bare-steel depot **never fills**. Boil-off outruns inflow at 1.60×–2.34× for 100 t tankers (and still 1.07×–1.56× at 150 t).
- **At an aggressive 2-day cadence:**
  - **With MLI (0.60 t/day):** **16 tanker visits** fill a Ship to its 1,500 t load (1,170 t LOX + 330 t LCH4, REPORTED, Block 2), losing **~18 tonnes** (18.0 t over 30 days; or ~54 t over 90 days and 16 visits at a 6-day cadence).
  - **Without MLI (bare steel):** **32–66 tanker visits**, boiling off **1,655–5,070 tonnes** just to fill one Ship.

### 4. Stated Assumption
SpaceX's published Starship specifications and NASA OIG `IG-26-004` (Mar 2026) are **silent on MLI** (`PUBLISHED` gap). However, NASA Marshall Space Flight Center confirmed on 22 Nov 2024 (`PUBLISHED`) that its HI-TTeMP thermal lab is testing prototype tank insulation materials for SpaceX's orbital propellant storage depot and Starship HLS, without publicly naming MLI or foam. That supports the engineering inference (`ASSUMED`) that high-performance tank insulation — MLI or equivalent — is part of any viable depot design.

### 5. Conclusion
A 0.71-tonne MLI blanket weighs less than a single Starlink V3 satellite, yet without it a Starship orbital depot bleeds propellant faster than tankers can deliver it. **MLI is not optional — it is the difference between a depot that fills and one that never does.**

---
*Revision history: Rev 1.0 (13 Dec 2026) — Initial draft for Kármán's Corner. Not published. Rev 1.1 (14 Dec 2026) — See revision line at top. Rev 1.2 (14 Dec 2026) — See revision line at top. Rev 1.3 (14 Dec 2026) — Ship Station load moved to the REPORTED Block 2 current baseline per Craig Hoenderop: 1,530.0 t volume-derived load → 1,500 t load (1,170 t LOX + 330 t LCH4, REPORTED, Block 2). Visit counts, losses and costs computed on 1,530.0 t were not recomputed.*
