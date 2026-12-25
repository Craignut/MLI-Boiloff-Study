# Booster Station — Monthly & Yearly Passive Boil-Off Cost Summary (30-Day & 365-Day Horizons)

**Prepared for:** Craig Hoenderop  
**Date:** 26 December 2026 (Australia/Sydney, AEDT)  
**Revision:** Rev 1.1 (local draft, corrects Rev 1.0 of 13 December 2026)  
*No item in this design is locked without Craig Hoenderop's explicit sign-off.*

---

## Correction (Rev 1.1)

Rev 1.0 carried the file 02 totals that divided the full launch cost by the Ship tank volumes separately for LOX and LCH4, charging the launch twice. Rev 1.1 uses the file 02 Rev 1.3 basis: the Booster Station launch amortised once over **3,650 t** (`PUBLISHED`) at **0.89 t/day** (`DERIVED`).

Scenario A daily: **~~$53,305~~** → **$10,973**.

## 1. Combined 0.89 t/day Methalox Passive Boil-Off Totals (`DERIVED`)

`daily cost = launch cost × 0.89 t/day ÷ 3,650 t`

| Horizon | Scenario A ($45M / hit, 2-Cycle) | Scenario B ($90M / hit, 1-Cycle) | Scenario C ($3.6M / hit, 25-Cycle, hw-only) |
| --- | --- | --- | --- |
| **1 Day** | **$10,973** ($10,972.60) | **$21,945** ($21,945.21) | **$878** ($877.81) |
| **30-Day Month** | **$329,178** | **$658,356** | **$26,334** |
| **365-Day Year** | **$4,005,000** (**$4.005M/yr**) | **$8,010,000** (**$8.010M/yr**) | **$320,400** (**$0.320M/yr**) |

*Before (Rev 1.0, Scenarios A and B only): 1 day ~~$53,305~~ / ~~$107,116~~; 30-day month ~~$1,599,154~~ / ~~$3,213,474~~; 365-day year ~~$19,456,372~~ / ~~$39,097,263~~. Scenario C was added later in file 02 Rev 1.2 at ~~$4,285/day~~, ~~$128,539/mo~~, ~~$1,563,891/yr~~.*

*Exactness note: On the 30-day monthly convention, Scenario A is **$329,178/month**. A 30.44-day calendar-average month (`365 ÷ 12`) gives **$333,750/month**. Scenario B on `365 ÷ 12` is **$667,500/month**. Scenario C on `365 ÷ 12` is **$26,700/month**.*

---

## 2. Unit Sensitivity — Cost of Losing Just 1 Litre per Day (`DERIVED`)

*Rev 1.0 priced 1 litre with the rounded Ship per-litre rates ($43/L, $55/L, $86/L, $111/L), which charge a full launch against one Ship tank volume. Rev 1.1 prices 1 litre of the Booster Station boil-off mix from the once-charged mass basis: corrected daily cost ÷ 1,098.6 L/day. That is $9.99/L (A), $19.98/L (B) and $0.80/L (C). 1 month = 30 days, 1 year = 365 days, 5 years = 1,825 days, 10 years = 3,650 days. The 3,650-day horizon is a day count, not the 3,650 t load.*

| Basis | 1 Day | 1 Month (30 d) | 1 Year (365 d) | 5 Years (1,825 d) | 10 Years (3,650 d) |
| --- | --- | --- | --- | --- | --- |
| **Scenario A ($45M) — boil-off mix ($9.99/L)** | $9.99 | $299.63 | $3,645.55 | $18,227.74 | $36,455.49 |
| **Scenario B ($90M) — boil-off mix ($19.98/L)** | $19.98 | $599.27 | $7,291.10 | $36,455.49 | $72,910.98 |
| **Scenario C ($3.6M) — boil-off mix ($0.80/L)** | $0.80 | $23.97 | $291.64 | $1,458.22 | $2,916.44 |

*Before (Rev 1.0): Scenario A LOX ($43/L) $43 / $1,290 / $15,695 / $78,475 / $156,950; Scenario A Fuel/LH2 ($55/L) $55 / $1,650 / $20,075 / $100,375 / $200,750; Scenario B LOX ($86/L) $86 / $2,580 / $31,390 / $156,950 / $313,900; Scenario B Fuel/LH2 ($111/L) $111 / $3,330 / $40,515 / $202,575 / $405,150.*

## Revision History
- **Rev 1.0 (13 Dec 2026):** Exported 30-day monthly, calendar-month reconciliation, yearly, and 1-L/day sensitivity tables from the 13 Dec 2026 session.
- **Rev 1.1 (26 Dec 2026, local draft):** Replaced the double-charged Ship-volume totals with the once-charged Booster Station basis. Scenario A ~~$53,305/day~~ → **$10,973/day**. Added Scenario C. Repriced the 1 litre per day sensitivity on the boil-off mix. Not published.
