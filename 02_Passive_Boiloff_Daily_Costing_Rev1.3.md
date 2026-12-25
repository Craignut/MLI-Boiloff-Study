# Booster Station — Passive Boil-Off Cost Report — Scenarios A, B & C

**Prepared for:** Craig Hoenderop  
**Date:** 26 December 2026 (Australia/Sydney, AEDT)  
**Revision:** Rev 1.3 (local draft, corrects Rev 1.2 of 24 December 2026)  
*No item in this design is locked without Craig Hoenderop's explicit sign-off.*

---

## Correction (Rev 1.3)

Rev 1.2 priced the daily boil-off by dividing the full launch cost by the Ship tank volumes, once for LOX (`1,040,800 L`) and again for LCH4 (`811,400 L`), then adding the two results. That imported Ship volumes into the Booster Station and charged the launch twice. The combined Scenario A result was **~~$53,305/day~~**, about `4.86×` the corrected value.

Rev 1.3 amortises the Booster Station's own launch **once** over the station load of **3,650 t** (`PUBLISHED`):

`daily cost = launch cost × 0.89 t/day ÷ 3,650 t`

Scenario A: **~~$53,305/day~~** → **$10,973/day**.

## Verified Inputs & Assumptions
- **Accepted passive boil-off rate (`DERIVED`, NASA MHTB + SHIIVER thermal baseline):** **0.89 t/day** combined methalox with 30-layer (25 mm, ~1.32 t) MLI and zero cryocoolers.
- **Booster Station load (`PUBLISHED`):** **3,650 t**.
- **Propellant mass split (`DERIVED`):** **76.0% LOX** (`676.7 kg/day`) / **24.0% LCH4** (`213.3 kg/day`). Used only to split the once-charged daily cost. The two shares sum to the launch cost once.
- **1 atm NBP densities (`PUBLISHED`, NIST):** LOX **1,141 kg/m³**, LCH4 **422 kg/m³**.
- **Daily boil-off volume (`DERIVED`):** **593.0 L/day LOX** + **505.5 L/day LCH4** = **1,098.6 L/day** combined. This volume is not the cost denominator.
- **Year basis:** 365 days. **Month basis:** 30 days.

## Scenarios (Separated — No Blended Numbers)
- **Scenario A — Two-Cycle Optimistic Basis (`ASSUMED`, unproven):** **$45M / hit**
- **Scenario B — Single-Cycle Brutally-Honest Basis (zero reuse credit):** **$90M / hit**
- **Scenario C — 25-Cycle Reuse Basis (`ASSUMED`, hardware amortisation only, refurb/ops excluded):** **$3.6M / hit**

| Propellant & Horizon | Scenario A ($45M / hit, 2-Cycle) | Scenario B ($90M / hit, 1-Cycle) | Scenario C ($3.6M / hit, 25-Cycle, hw-only) |
| --- | --- | --- | --- |
| **LOX (76.0% mass share) — Daily** | $8,339.18 / day | $16,678.36 / day | $667.13 / day |
| **LOX — Monthly (30 d)** | $250,175.34 / mo | $500,350.68 / mo | $20,014.03 / mo |
| **LOX — Yearly (365 d)** | $3,043,800 / yr | $6,087,600 / yr | $243,504 / yr |
| **LCH4 (24.0% mass share) — Daily** | $2,633.42 / day | $5,266.85 / day | $210.67 / day |
| **LCH4 — Monthly (30 d)** | $79,002.74 / mo | $158,005.48 / mo | $6,320.22 / mo |
| **LCH4 — Yearly (365 d)** | $961,200 / yr | $1,922,400 / yr | $76,896 / yr |
| **Combined Total (0.89 t/day) — Daily** | **$10,973 / day** ($10,972.60) | **$21,945 / day** ($21,945.21) | **$878 / day** ($877.81) |
| **Combined Total — Monthly (30 d)** | **$329,178 / mo** | **$658,356 / mo** | **$26,334 / mo** |
| **Combined Total — Yearly (365 d)** | **$4.005M / yr** ($4,005,000) | **$8.010M / yr** ($8,010,000) | **$0.320M / yr** ($320,400) |

*Rounding note: Scenario C daily shares round to $667.13 + $210.67 = $877.80, one cent under the rounded combined $877.81. The unrounded shares sum to the unrounded combined cost.*

## Before and After (Combined Totals)

| Horizon | Scenario A before | Scenario A after | Scenario B before | Scenario B after | Scenario C before | Scenario C after |
| --- | --- | --- | --- | --- | --- | --- |
| Daily | ~~$53,305~~ | **$10,973** | ~~$107,116~~ | **$21,945** | ~~$4,285~~ | **$878** |
| Monthly (30 d) | ~~$1,599,154~~ | **$329,178** | ~~$3,213,474~~ | **$658,356** | ~~$128,539~~ | **$26,334** |
| Yearly (365 d) | ~~$19,456,372~~ | **$4,005,000** | ~~$39,097,263~~ | **$8,010,000** | ~~$1,563,891~~ | **$320,400** |

## Conclusion — MLI Is Essential
Even *with* the 1.32 t 30-layer MLI blanket installed (and zero cryocoolers), residual passive boil-off at `0.89 t/day` still gives away **$8.010M/year (Scenario B)**, **$4.005M/year (Scenario A)**, or **$0.320M/year (Scenario C, hardware amortisation only before refurb/ops)** in delivered propellant value. Without MLI (bare stainless at ~26.7–39.0 t/day, emptying a ship in 34–60 days per the Nov 2026 boil-off paper), passive losses are ~30–40× worse — making MLI a non-negotiable baseline requirement.

## Revision History
- **Rev 1.0 (13 Dec 2026):** Initial stacked costing table for 0.89 t/day passive boil-off.
- **Rev 1.1 (13 Dec 2026):** Separated Scenario A and Scenario B side by side with no blended figures.
- **Rev 1.2 (24 Dec 2026):** Added Scenario C (25-cycle reuse, $3.6M/hit hardware-only amortisation, excluding refurbishment and launch operations) side by side with Scenarios A and B.
- **Rev 1.3 (26 Dec 2026, local draft):** Corrected the double charge and the Ship tank-volume denominator. Launch cost amortised once over the 3,650 t Booster Station load. Combined daily cost: Scenario A ~~$53,305~~ → **$10,973**; Scenario B ~~$107,116~~ → **$21,945**; Scenario C ~~$4,285~~ → **$878**. Not published.
