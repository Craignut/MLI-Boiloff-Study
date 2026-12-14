# LEO Transferable Propellant Cost per Litre — 2-Cycle & 1-Cycle Scenarios

**Rev 1.1 (14 Dec 2026):** Ship Station load moved to the REPORTED Block 2 current baseline per Craig Hoenderop (reported figures over derived). LOX — full Ship pad-loaded (main + header), Scenario A and Scenario B: 1,187.6 t → 1,170 t. LH2 / Fuel — full Ship tank + 19.4 m³ header, Scenario A and Scenario B, relabelled LCH4: 57.4 t LH2 → 330 t LCH4. Total: Ship Station baseline load 1,500 t (1,170 t LOX + 330 t LCH4), REPORTED, Block 2. Litre and $/L values were not recomputed. The LH2 — vol.-limited main tank (792 m³) 56.1 t rows were not changed.

**Prepared for:** Craig Hoenderop (`Craig, engineer`)  
**Date:** 13 December 2026 (Australia/Melbourne, AEDT)  
**Revision:** Rev 1.1  
*No item in this design is locked without Craig Hoenderop's explicit sign-off.*

---

## 1. Launch-Cost Benchmark Scope Check (`PUBLISHED`)
- **Voyager Technologies FY2025 SEC Form 10-K (filed 10 Mar 2026, Note 21 — SEC EDGAR):** **US$90.0M** all-up customer price for one dedicated Starship launch (Starlab, ~2029). Does **not** disclose whether SpaceX recovers both stages, one stage, or flies expendable.
- **Payload Research (Jan 2024 build model):** **~$90M** per-vehicle manufacturing cost for one full stack (excluding launch ops and recovery), split ~70% Super Heavy booster (~$63M) and ~30% Ship (~$27M) — a *build* split, not a *recovery* split.
- **The Aerospace Corporation (Jones et al., Jun 2026):** Explicitly assumes both Super Heavy and Starship upper stage are recovered and reused 10× (full reuse), using $50M–$100M initial launch/vehicle value plus 20%–35% combined marginal cost per flight. Does not split booster vs. ship recovery cost.
- **Tim Farrar / SpaceX S-1 note (TechCrunch, 26 May 2026):** **Up to US$100M/launch** explicitly models partial reuse — booster refurbished, upper-stage Ship expended/re-manufactured.
- **Recovery split gap (`PUBLISHED` gap):** No published source separates booster recovery/refurbishment cost from ship recovery/refurbishment cost.

---

## 2. Settled Headline Per-Litre Rates (Full Starship V3 Ship Pad-Loaded Tankage)
*Numerator: US$90.0M all-up benchmark (`PUBLISHED`). Densities at 1 atm NBP (`PUBLISHED`, NIST WebBook): LOX **1,141 kg/m³**, LH2 **70.80 kg/m³**, LCH4 **422 kg/m³**. Full V3 Ship main + header volumes (`PUBLISHED` / `DERIVED`): **LOX 1,040,800 L** (`1,023 m³` main + `17.8 m³` header = `1,040.8 m³`, `1,187.55 t` at 1 atm NBP); **Fuel tank 811,400 L** (`792 m³` main + `19.4 m³` header = `811.4 m³`). Excludes boil-off and ~$900k/flight ground cryo purchase.*

| Scenario | Launch Cost Numerator | LOX Cost per Litre (`DERIVED`) | LH2 / Fuel Tank Cost per Litre (`DERIVED`) |
| --- | --- | --- | --- |
| **Scenario A — Two-Cycle Optimistic (`ASSUMED`, unproven)** | **$45.0M / hit** ($90M ÷ 2 cycles per booster & ship) | **$43/L** (exact **$43.24/L**, 4,324 ¢/L) | **$55/L** (exact **$55.46/L**, 5,546 ¢/L) |
| **Scenario B — Single-Cycle Brutally Honest (zero reuse credit)** | **$90.0M / hit** (1 cycle per booster & ship) | **$86/L** (exact **$86.47/L**, 8,647 ¢/L) | **$111/L** (exact **$110.92/L**, 11,092 ¢/L) |

---

## 3. LOX Denominator Audit & Correction Note
- An initial intermediate pass narrowed the LOX denominator to **108,677 L** (`100 t` orbital delivery + `24 t` landing header = `124,000 kg ÷ 1.141 kg/L`), which produced `$414.07/L` (at $45M) and `$828.15/L` (at $90M).
- Craig disputed `$414.07/L` and required every litre loaded on the Ship on the pad in the denominator (`1,023 m³` main + `17.8 m³` header = **1,040,800 L**):
  - **Scenario A ($45M):** `$45,000,000 ÷ 1,040,800 L` = **US$43.24/L** (**$43/L** rounded).
  - **Scenario B ($90M):** `$90,000,000 ÷ 1,040,800 L` = **US$86.47/L** (**$86/L** rounded).
- *(Reference — full Starship V3 stack pad-liftoff cryo including Super Heavy: `6,374 m³` total cryo = `3,473 m³` LOX + `2,901 m³` LCH4 gives `$7.06/L` across all pad litres / `$12.96/L` on full-stack LOX at $45M, and `$14.12/L` / `$25.91/L` at $90M.)*

---

## 4. Reference Orbital-Delivery-Only & +1 Depot Launch Tables (`DERIVED`)

**Ship Station baseline load: 1,500 t (1,170 t LOX + 330 t LCH4), REPORTED, Block 2.**

### Scenario A — US$45M/Hit Two-Cycle Basis
| Basis (Per US$45M Flight) | Mass & Volume (`DERIVED`) | Cost per Litre (`DERIVED`) | With +1 Depot Launch (16 flt / 15 loads, $720M) |
| --- | --- | --- | --- |
| **LOX — full Ship pad-loaded (main + header)** | 1,170 t (1,040,800 L) | **$43.24/L** (4,324 ¢/L) | **$46.12/L** (4,612 ¢/L) |
| **LOX — orbital load only (100 t)** | 100.0 t (87,642 L) | $513.45/L (51,345 ¢/L) | $547.68/L (54,768 ¢/L) |
| **LOX — orbital load + 24 t landing header** | 124.0 t (108,677 L) | $414.07/L (41,407 ¢/L) | $441.68/L (44,168 ¢/L) |
| **LH2 — vol.-limited main tank (792 m³)** | 56.1 t (792,000 L) | $56.82/L (5,682 ¢/L) | $60.61/L (6,061 ¢/L) |
| **LCH4 — full Ship tank + 19.4 m³ header** | 330 t LCH4 (811,400 L) | **$55.46/L** (5,546 ¢/L) | **$59.15/L** (5,915 ¢/L) |

### Scenario B — US$90M/Hit Single-Cycle Basis
| Basis (Per US$90M Single-Cycle Flight) | Mass & Volume (`DERIVED`) | Cost per Litre (`DERIVED`) | With +1 Depot Launch (16 flt / 15 loads, $1,440M) |
| --- | --- | --- | --- |
| **LOX — full Ship pad-loaded (main + header)** | 1,170 t (1,040,800 L) | **$86.47/L** (8,647 ¢/L) | **$92.24/L** (9,224 ¢/L) |
| **LOX — orbital load only (100 t)** | 100.0 t (87,642 L) | $1,026.90/L (102,690 ¢/L) | $1,095.36/L (109,536 ¢/L) |
| **LOX — orbital load + 24 t landing header** | 124.0 t (108,677 L) | $828.15/L (82,815 ¢/L) | $883.35/L (88,335 ¢/L) |
| **LH2 — vol.-limited main tank (792 m³)** | 56.1 t (792,000 L) | $113.64/L (11,364 ¢/L) | $121.21/L (12,121 ¢/L) |
| **LCH4 — full Ship tank + 19.4 m³ header** | 330 t LCH4 (811,400 L) | **$110.92/L** (11,092 ¢/L) | **$118.31/L** (11,831 ¢/L) |

Litre and $/L values are still on the earlier volume basis (1,040,800 L LOX / 811,400 L fuel) and have not been recomputed for the 1,500 t baseline; pending Craig's sign-off. The 'LH2 — vol.-limited main tank (792 m³) 56.1 t' rows still carry the hydrogen-density fault and were not changed in this PR.

## Revision History
- **Rev 1.1 (14 Dec 2026):** Ship Station load moved to the REPORTED Block 2 current baseline per Craig Hoenderop (reported figures over derived). LOX — full Ship pad-loaded (main + header), Scenario A and Scenario B: 1,187.6 t → 1,170 t. LH2 / Fuel — full Ship tank + 19.4 m³ header, Scenario A and Scenario B, relabelled LCH4: 57.4 t LH2 → 330 t LCH4. Total: Ship Station baseline load 1,500 t (1,170 t LOX + 330 t LCH4), REPORTED, Block 2. Litre and $/L values were not recomputed. The LH2 — vol.-limited main tank (792 m³) 56.1 t rows were not changed.
- **Rev 1.0 (13 Dec 2026):** Exported verified 2-cycle and 1-cycle tables and LOX denominator correction from the 13 Dec 2026 session.
