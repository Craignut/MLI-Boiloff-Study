# Booster Station and Ship Station — The Never-Fills Study: Bare Ship (No MLI) vs. Foam-Only vs. 30-Layer MLI


**Rev 1.9 (26 Dec 2026, local draft):** Section 1 dollar columns corrected. Before, the Booster Station break-even burn used the file 02 figures that divided the full launch cost by the Ship tank volumes separately and charged the launch twice: LOX $25,501/day ($9.31M/yr) and $51,002/day ($18.62M/yr); LCH4 $27,804/day ($10.15M/yr) and $56,114/day ($20.48M/yr); combined ~~$53,305/day ($19.46M/yr)~~ and ~~$107,116/day ($39.10M/yr)~~. After, the launch is amortised once over the 3,650 t Booster Station load at 0.89 t/day, and the LOX and LCH4 rows are the 76.0% / 24.0% mass-share split of that once-charged cost: LOX $8,339/day ($3.044M/yr) and $16,678/day ($6.088M/yr); LCH4 $2,633/day ($0.961M/yr) and $5,267/day ($1.922M/yr); combined **$10,973/day ($4.005M/yr)** and **$21,945/day ($8.010M/yr)**. Mass rates, volumes, visit counts and never-fills verdicts are unchanged. Not published.


**Rev 1.8 (14 Dec 2026, AEDT):** Ship Station rows moved from the Booster Station's 0.89 t/day to the Ship Station's own 0.60 t/day with MLI (DERIVED, accepted by Craig Hoenderop 14 Dec 2026; new Section 5), and Ship visit counts recomputed on the 1,500 t baseline load (Craig Hoenderop's "fix all", 14 Dec 2026). Section 2 MLI row, before: "30-Layer MLI (Rev 1.1 baseline)", 0.89 t/day (1,099 L/d), every 112.4 d, 0.05× / 0.11× / 0.21×; after: "30-Layer MLI — Ship Station", 0.60 t/day (723.0 L/d), every 166.7 d, 0.036× / 0.072× / 0.144×. Section 3 Ship depot, With MLI, before: 0.89 t/day, 6-day 17 visits · 96 d · 85 t, 2-day 17 visits · 32 d · 28 t; after: 0.60 t/day, 6-day 16 visits · 90 d · 54.0 t, 2-day 16 visits · 30 d · 18.0 t. Bare 304 2-day, before 34 visits · 66 d · 1,762 t (still on 1,600 t after Rev 1.2); after 32 visits · 62 d · 1,655.4 t. Bare Coracle / Aged 304 2-day, before 70 visits · 138 d · 5,382 t; after 65 visits · 128 d · 4,992 t. Section 1 inputs now say that 0.89 t/day is the Booster Station rate. Title now names both reference categories (labelling rule). Booster Station rows, 6-day never-fills verdicts and bare/foam rates are unchanged. Revisions 1.3 to 1.7 were local-only (not on GitHub), so this revision is numbered 1.8.

**Rev 1.2 (14 Dec 2026):** Ship Station load moved to the REPORTED Block 2 current baseline per Craig Hoenderop: 1,600 t → 1,500 t (1,170 t LOX + 330 t LCH4). The label next to that figure moved from PUBLISHED / V3 to REPORTED (Block 2). Booster Station 3,650 t unchanged. The 0.89 t/day rate on Ship rows was left unchanged.

**Prepared for:** Craig Hoenderop  
**Date:** 13 December 2026 (Australia/Melbourne, AEDT)  
**Revision:** Rev 1.9 (local draft, corrects Rev 1.8)  
*No item in this design is locked without Craig Hoenderop's explicit sign-off.*

---

## 1. Break-Even Transfer Rate (At or Below This Rate, the Tank NEVER Fills)
*Inputs: Option A Rev 1.1 MLI passive boil-off **0.89 t/day** (76.0% LOX / 24.0% LCH4) is the **Booster Station** rate used in this Section 1 table; the **Ship Station with MLI uses 0.60 t/day** (Section 5); capacities: **3,650 t** Super Heavy Booster Station (`PUBLISHED`), **1,500 t (1,170 t LOX + 330 t LCH4)** Starship Ship (`REPORTED` (Block 2), 1,023 m³ LOX + 792 m³ LCH4 main tanks). Tanker payload benchmark: **100 t/flight** (`ASSUMED`).*

| Component | Break-Even Mass Rate (`DERIVED`) | Break-Even Volume Rate (`DERIVED`) | Scenario A Burn ($45M/hit) | Scenario B Burn ($90M/hit) |
| --- | --- | --- | --- | --- |
| **LOX (1,141 kg/m³)** | **0.677 t/day** (676.7 kg/d) | **593.0 L/day** | $8,339 / day ($3.044M/yr) | $16,678 / day ($6.088M/yr) |
| **LCH4 (422 kg/m³)** | **0.213 t/day** (213.3 kg/d) | **505.5 L/day** | $2,633 / day ($0.961M/yr) | $5,267 / day ($1.922M/yr) |
| **Combined Methalox (with MLI)** | **0.890 t/day** *(1 × 100 t flt / 112.4 d)* | **1,098.6 L/day** | **$10,973 / day ($4.005M/yr)** | **$21,945 / day ($8.010M/yr)** |
| *Contrast: Bare Stainless (no MLI)* | ***26.7–39.0 t/day*** *(1 × 100 t flt / 2.56–3.75 d)* | *~32,957–48,100 L/day* | *Never fills at 6-day cadence* | *Never fills at 6-day cadence* |

---

## 2. Bare Ship vs. Foam-Only vs. MLI — Boil-Off-to-Inflow Ratios (Ship, 1,500 t (1,170 t LOX + 330 t LCH4), REPORTED (Block 2))
*Sources: `Starship_Boil-off_Hoenderop_Nov2026.pdf`, Coracle Research, and NASA SHIIVER (NTRS 20205008233 / 20260001336).*

| Configuration | Boil-Off Rate (`DERIVED` / `PUBLISHED`) | Break-Even 100 t Cadence | Boil-Off / Inflow at 6-day (16.67 t/d) | Boil-Off / Inflow at 12-day (8.33 t/d) | Boil-Off / Inflow at 24-day (4.17 t/d) | Verdict at Realistic Cadence |
| --- | --- | --- | --- | --- | --- | --- |
| **30-Layer MLI — Ship Station (950 m², current baseline; Section 5)** | **0.60 t/day** (723.0 L/d) | Every **166.7 d** | **0.036×** | **0.072×** | **0.144×** | **Fills cleanly** |
| **Foam-only / SOFI (5 cm + white)** *(NASA SHIIVER: 30–40 mW/m·K)* | **7.1 t/day** | Every **14.1 d** | **0.43×** | **0.85×** | **1.70×** | Marginal; **never fills** at 24 d |
| **Bare Polished 304 Ship — NO MLI** *(Nov 2026 paper, 88 kW)* | **26.7 t/day** (32,957 L/d; 20.3 t LOX + 6.4 t LCH4) | Every **3.75 d** | **1.60×** *(1.07× even at 150 t/flt)* | **3.20×** | **6.41×** | **NEVER FILLS** |
| **Bare Ship — Coracle Central / Aged 304** *(130 kW)* | **39.0 t/day** (2.4 %/d; empty 34–41 d) | Every **2.56 d** | **2.34×** *(1.56× even at 150 t/flt)* | **4.68×** | **9.36×** | **NEVER FILLS** |

*(Bare Super Heavy 3,650 t depot without MLI loses **64 t/day** — break-even is a 100 t tanker every **1.56 days**, a **3.8×** boil-off-to-inflow failure at NASA's 6-day cadence.)*

---

## 3. Tanker Visits Required to Fill One Depot Unit & Depart Full (`DERIVED`)
*100 t delivered per tanker visit (`ASSUMED`); discrete arrivals every 6 days (NASA target, OIG `IG-26-004`) or every 2 days (48-hr cadence). Boil-off accrues across the `N − 1` intervals between Visit 1 and Visit `N`.*

### Starship Ship Depot (1,500 t (1,170 t LOX + 330 t LCH4) full — REPORTED (Block 2); 1,023 m³ LOX + 792 m³ LCH4)
| Case | 6-Day Cadence (NASA Target) | 2-Day Cadence (48-hr) |
| --- | --- | --- |
| **With MLI (0.60 t/day, Ship Station)** | **16 visits** · 90 d · 54.0 t boiled off | **16 visits** · 30 d · 18.0 t boiled off |
| **Bare 304 — NO MLI (26.7 t/day)** | **NEVER FILLS** *(loses 160 t / 6 d)* | **32 visits** · 62 d · **1,655.4 t** boiled off |
| **Bare Coracle / Aged 304 — NO MLI (39.0 t/day)** | **NEVER FILLS** *(loses 234 t / 6 d)* | **65 visits** · 128 d · **4,992 t** boiled off |

### Super Heavy Booster Station (3,650 t full — Option A Rev 1.1)
| Case | 6-Day Cadence (NASA Target) | 2-Day Cadence (48-hr) |
| --- | --- | --- |
| **With MLI (0.89 t/day)** | **39 visits** · 228 d · 203 t boiled off | **38 visits** · 74 d · 66 t boiled off |
| **Bare 304 — NO MLI (26.7 t/day)** *(ship rate applied)* | **NEVER FILLS** *(loses 160 t / 6 d)* | **78 visits** · 154 d · **4,112 t** boiled off |
| **Bare Coracle / Aged 304 — NO MLI (39.0 t/day)** | **NEVER FILLS** *(loses 234 t / 6 d)* | **163 visits** · 324 d · **12,636 t** boiled off |

*(On a bare 3,650 t Super Heavy's own `64 t/day` bare boil-off, even a 2-day cadence NEVER FILLS — losing 128 t every 2 days against a 100 t delivery.)*

---

## 4. SpaceX Published Plan & NASA Marshall MLI Disclosure Check (`PUBLISHED`)
- **SpaceX Technical Specifications & Jun 2026 Roadshow:** Silent on MLI, foam, sunshields, or tank insulation for the Starship tanker/depot.
- **NASA Marshall Space Flight Center (22 Nov 2024):** Confirmed its HI-TTeMP thermal lab is testing *"current materials being designed for vehicles like SpaceX's orbital propellant storage depot and Starship HLS"* to insulate LOX and LCH4 — **material type (MLI vs. foam vs. coating) is not publicly disclosed**.
- **NASA OIG `IG-26-004` (10 Mar 2026):** Outlines the >200-day LEO depot aggregation (>10 tankers, 6-day cadence target) and flags cryogenic fluid management as a top unverified risk, without naming MLI or foam.

## 5. Where the Ship Station's 0.60 t/day Comes From (`DERIVED`)
- **Source:** Craig Hoenderop's Nov 2026 boil-off paper (`Starship_Boil-off_Hoenderop_Nov2026.pdf`), best passive Ship case. It is a derived figure, not a published one. Accepted by Craig Hoenderop as the current baseline (14 Dec 2026).
- **Inputs:** a 1 W/m² residual heat flux through the MLI blanket (`ASSUMED`, a conservative installed value; ground tests give about 0.67 W/m² for SHIIVER coupons and 0.22 W/m² for MHTB, `PUBLISHED`) over 950 m² (`DERIVED`, back-calculated from the 1.95 kW), plus 1 kW of attachment and plumbing leak (`ASSUMED`).
- **Result:** 950 m² × 1 W/m² + 1,000 W = 1.95 kW total heat leak, giving **0.60 t/day** = 0.0400 %/day of the 1,500 t baseline load (`DERIVED`).
- **Consistency check:** 1.95 kW × 86,400 s ÷ 600 kg = 280.8 kJ/kg effective latent heat (`DERIVED`), against about 278 kJ/kg for a LOX/LCH4 blend at mixture ratio 3.6 (`DERIVED`).
- **Split by load mass (`ASSUMED`):** 468.0 kg/day LOX (410.2 L at 1,141 kg/m³) + 132.0 kg/day LCH4 (312.8 L at 422 kg/m³) = **723.0 L/day**, on the REPORTED 1,170 t LOX / 330 t LCH4 baseline.
- **Scope:** 0.60 t/day is the Ship Station **with MLI**. The 0.89 t/day in Sections 1 and 3 is the Booster Station with MLI. The 26.7 and 39.0 t/day figures are the Ship **without MLI**.

## Revision History
- **Rev 1.0 (13 Dec 2026):** Initial MLI break-even and cadence fill-time table.
- **Rev 1.1 (13 Dec 2026):** Extended with bare-ship (`26.7–39.0 t/day`), foam-only (`7.1 t/day`), discrete tanker-visit counts (`34–70` vs. `17`), and SpaceX/NASA Marshall disclosure check.
- **Rev 1.2 (14 Dec 2026):** Ship Station load moved to the REPORTED Block 2 current baseline per Craig Hoenderop: 1,600 t → 1,500 t (1,170 t LOX + 330 t LCH4). The label next to that figure moved from PUBLISHED / V3 to REPORTED (Block 2). Booster Station 3,650 t unchanged. The 0.89 t/day rate on Ship rows was left unchanged.
- **Rev 1.3 – Rev 1.7 (14 Dec 2026):** Local-only revisions, not published to GitHub. Listed so that the numbers are not reused.
- **Rev 1.8 (14 Dec 2026, AEDT):** Ship Station rows moved from 0.89 to 0.60 t/day; Ship visit counts recomputed on 1,500 t (MLI 17 → 16 visits; bare 304 34 → 32; bare Coracle 70 → 65); Section 5 (0.60 t/day derivation) added; title names Booster Station and Ship Station. See the revision line at the top.
- **Rev 1.9 (26 Dec 2026, local draft):** Section 1 Booster Station dollar columns corrected from the double-charged Ship-volume basis to the launch amortised once over 3,650 t. Combined Scenario A ~~$53,305/day~~ → **$10,973/day**; Scenario B ~~$107,116/day~~ → **$21,945/day**. Not published.
