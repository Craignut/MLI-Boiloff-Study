# MLI Boil-Off Study — LEO Propellant Costing, Passive Boil-Off & MLI

**Date:** 26 December 2026  
**Revision:** Rev 1.1 (local draft, corrects the repository index Rev 1.0 of 13 December 2026)

*No item in this design is locked without Craig Hoenderop's explicit sign-off.*

> **Errata (local draft, 26 December 2026):** Booster Station passive boil-off cost, Scenario A: ~~$53,305/day~~ → **$10,973/day**. The earlier figure divided the full launch cost by the Ship tank volumes separately for LOX and LCH4, which charged the launch twice and was about 4.86× too high. The corrected basis amortises the Booster Station launch once over the 3,650 t station load at 0.89 t/day. Scenario B: ~~$107,116/day~~ → **$21,945/day**. Scenario C: ~~$4,285/day~~ → **$878/day**. This note is a local draft and is not published.

> **Active cryocooling / zero-boil-off:** This repository covers passive MLI boil-off costing only. For the Ship Station active cryocooling and zero-boil-off design, see [Craignut/starship-station](https://github.com/Craignut/starship-station).

---

## Study Files

1. [`01_LEO_Propellant_Cost_Per_Litre_Rev1.0.md`](01_LEO_Propellant_Cost_Per_Litre_Rev1.0.md) — filename Rev 1.0; content is Ship Station Rev 1.3. Per-litre LEO propellant cost for the Ship Station 1,500 t baseline load, with the launch cost charged once. Not changed by this boil-off cost correction.
2. [`02_Passive_Boiloff_Daily_Costing_Rev1.3.md`](02_Passive_Boiloff_Daily_Costing_Rev1.3.md) — Rev 1.3 local draft. Booster Station daily, 30-day monthly and 365-day yearly cost of the 0.89 t/day passive methalox boil-off, Scenarios A, B and C, launch amortised once over 3,650 t. Supersedes Rev 1.2 and Rev 1.1, which remain on the live repository until sign-off.
3. [`03_Monthly_Yearly_Boiloff_Summary_Rev1.1.md`](03_Monthly_Yearly_Boiloff_Summary_Rev1.1.md) — Rev 1.1 local draft. 30-day monthly and yearly boil-off cost totals on the corrected basis, and the cost of losing 1 litre per day of the boil-off mix.
4. [`04_Bare_Ship_vs_MLI_Never_Fills_Comparison_Rev1.1.md`](04_Bare_Ship_vs_MLI_Never_Fills_Comparison_Rev1.1.md) — filename Rev 1.1; live content is Rev 1.8. Local draft of the correction is `04_Bare_Ship_vs_MLI_Never_Fills_Comparison_Rev1.9.md`: Section 1 Booster Station dollar columns moved from ~~$53,305/day~~ to **$10,973/day** (Scenario A) and from ~~$107,116/day~~ to **$21,945/day** (Scenario B).
5. [`05_Starship_with_MLI_Draft_Paper_Rev1.0.md`](05_Starship_with_MLI_Draft_Paper_Rev1.0.md) — filename Rev 1.0; content is Ship Station Rev 1.5. Ship Station draft paper. Its current boil-off costs already charge the Ship launch once. Not changed by this correction.

---

## Corrected Booster Station Passive Boil-Off Cost

| Scenario | Launch basis | Daily | 30-day month | 365-day year |
| --- | --- | --- | --- | --- |
| A | $45M (ASSUMED) | **$10,973/day** ($10,972.60) | $329,178 | $4.005M |
| B | $90M (ASSUMED) | **$21,945/day** ($21,945.21) | $658,356 | $8.010M |
| C | $3.6M, 25-cycle hardware only (ASSUMED) | **$878/day** ($877.81) | $26,334 | $0.320M |

All three costs are DERIVED: launch cost × 0.89 t/day ÷ 3,650 t.

---

## Revision History

- **Rev 1.0 (13 Dec 2026):** Initial repository release of the five MLI and boil-off study files.
- **Rev 1.1 (26 Dec 2026, local draft):** Index note for the Booster Station boil-off cost correction. Scenario A ~~$53,305/day~~ → **$10,973/day**. Not published.
