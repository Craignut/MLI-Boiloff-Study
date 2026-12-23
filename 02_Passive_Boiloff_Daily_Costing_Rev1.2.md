# Booster Station Rev 1.2 Passive Boil-Off Cost Report — Scenarios A, B & C

**Prepared for:** Craig Hoenderop (`Craig, engineer`)  
**Date:** 24 December 2026 (Australia/Melbourne, AEDT)  
**Revision:** Rev 1.2 (updated from Rev 1.1, 13 Dec 2026)  
*No item in this design is locked without Craig Hoenderop's explicit sign-off.*

---

## Verified Inputs & Assumptions
- **Accepted passive boil-off rate (`DERIVED`, NASA MHTB + SHIIVER thermal baseline):** **0.89 t/day** combined methalox with 30-layer (25 mm, ~1.32 t) MLI and zero cryocoolers (`Option_A_Booster_Station_Schematics_Rev1.1_6Dec2026.pdf`, 1 W/m² + 1 kW basis; updated from 0.92 t/day in `Starship_Boil-off_Hoenderop_Nov2026.pdf`).
- **Propellant mass split (`DERIVED`):** **76.0% LOX** (`676.7 kg/day`) / **24.0% LCH4** (`213.3 kg/day`), scaled from `Starship_Boil-off_Hoenderop_Nov2026.pdf` (`20.3 t/d LOX + 6.4 t/d LCH4`).
- **1 atm NBP densities (`PUBLISHED`, NIST):** LOX **1,141 kg/m³**, LCH4 **422 kg/m³**.
- **Daily boil-off volume (`DERIVED`):** **593.0 L/day LOX** + **505.5 L/day LCH4** = **1,098.6 L/day** combined.
- **LCH4 pricing basis:** Uses the fuel-tank per-litre proxy (**$55/L** Scenario A; **$111/L** Scenario B; **$4.44/L** Scenario C), which matches LCH4 identically on the 811,400 L V3 fuel-tank volume basis (`$45M / $90M / $3.6M ÷ 811,400 L`).

## Scenarios (Separated — No Blended Numbers)
- **Scenario A — Two-Cycle Optimistic Basis (`ASSUMED`, unproven):** **$45M / hit** (LOX **$43/L**, LCH4/fuel **$55/L**)
- **Scenario B — Single-Cycle Brutally-Honest Basis (zero reuse credit):** **$90M / hit** (LOX **$86/L**, LCH4/fuel **$111/L**)
- **Scenario C — 25-Cycle Reuse Basis (`ASSUMED`, hardware amortisation only, refurb/ops excluded):** **$3.6M / hit** (LOX **$3.44/L**, LCH4/fuel **$4.44/L**; scaled on Falcon 9's 25-flight accounting life per SpaceX's 2026 IPO prospectus)

| Propellant & Horizon | Scenario A ($45M / hit, 2-Cycle) | Scenario B ($90M / hit, 1-Cycle) | Scenario C ($3.6M / hit, 25-Cycle, hw-only) |
| --- | --- | --- | --- |
| **LOX (593.0 L/day) — Daily** | $25,501 / day | $51,002 / day | $2,040 / day |
| **LOX — Monthly (30 d)** | $765,031 / mo | $1,530,061 / mo | $61,202 / mo |
| **LOX — Yearly (365 d)** | $9,307,873 / yr | $18,615,746 / yr | $744,630 / yr |
| **LCH4 (505.5 L/day) — Daily** | $27,804 / day | $56,114 / day | $2,245 / day |
| **LCH4 — Monthly (30 d)** | $834,123 / mo | $1,683,412 / mo | $67,336 / mo |
| **LCH4 — Yearly (365 d)** | $10,148,499 / yr | $20,481,517 / yr | $819,261 / yr |
| **Combined Total (1,098.6 L/day) — Daily** | **$53,305 / day** | **$107,116 / day** | **$4,285 / day** |
| **Combined Total — Monthly (30 d)** | **$1,599,154 / mo (~$1.60M/mo)** | **$3,213,474 / mo (~$3.21M/mo)** | **$128,539 / mo (~$0.13M/mo)** |
| **Combined Total — Yearly (365 d)** | **$19,456,372 / yr (~$19.5M/yr)** | **$39,097,263 / yr (~$39.1M/yr)** | **$1,563,891 / yr (~$1.56M/yr)** |

## Conclusion — MLI Is Essential
Even *with* the 1.32 t 30-layer MLI blanket installed (and zero cryocoolers), residual passive boil-off at `0.89 t/day` still gives away **~$39.1M/year (Scenario B)**, **~$19.5M/year (Scenario A)**, or **~$1.56M/year (Scenario C, hardware amortisation only before refurb/ops)** in delivered propellant value. Without MLI (bare stainless at ~26.7–39.0 t/day, emptying a ship in 34–60 days per the Nov 2026 boil-off paper), passive losses are ~30–40× worse — making MLI a non-negotiable baseline requirement.

## Revision History
- **Rev 1.0 (13 Dec 2026):** Initial stacked costing table for 0.89 t/day passive boil-off.
- **Rev 1.1 (13 Dec 2026):** Separated Scenario A and Scenario B side by side with no blended figures.
- **Rev 1.2 (24 Dec 2026):** Added Scenario C (25-cycle reuse, $3.6M/hit hardware-only amortisation scaled on Falcon 9's 25-flight accounting life, excluding refurbishment and launch operations) side by side with Scenarios A and B, per Craig Hoenderop's voice request.
