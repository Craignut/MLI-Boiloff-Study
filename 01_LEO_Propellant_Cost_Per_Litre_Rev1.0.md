# Ship Station — LEO Transferable Propellant Cost per Litre — 2-Cycle & 1-Cycle Scenarios

**Rev 1.3 (14 Dec 2026, AEDT):** Litres and $/L recomputed on the Ship Station baseline load, 1,500 t (1,170 t LOX + 330 t LCH4, REPORTED, Block 2), at 1 atm NBP densities (Craig Hoenderop's "fix all", 14 Dec 2026). Before: LOX 1,040,800 L, $43.24/L (A) and $86.47/L (B); fuel 811,400 L, $55.46/L (A) and $110.92/L (B); +1 depot LOX $46.12/L and $92.24/L, LCH4 $59.15/L and $118.31/L (tank-volume basis). After: LOX 1,025,416 L (1,170 t ÷ 1,141 kg/m³), $43.88/L (A) and $87.77/L (B); LCH4 781,991 L (330 t ÷ 422 kg/m³), $57.55/L (A) and $115.09/L (B); +1 depot LOX $46.81/L and $93.62/L, LCH4 $61.38/L and $122.76/L. The tank volumes (1,040.8 m³ / 811.4 m³, 1,530.0 t at 1 atm NBP) are kept as a DERIVED cross-check only. Removed: both "LH2 — vol.-limited main tank (792 m³)" 56.1 t rows ($56.82/L, $60.61/L, $113.64/L, $121.21/L) and the unused LH2 density (70.80 kg/m³), because the Ship Station is LOX/LCH4. Title now opens with "Ship Station" (labelling rule). Rev 1.2 was a local-only revision (not on GitHub), so this revision is numbered 1.3. Orbital-load rows (100 t; 124 t) are unchanged. **Double-count fix (Rev 1.3, 14 Dec 2026, 5:09 PM AEDT):** before, the full launch cost was charged once against the LOX litres and again against the LCH4 litres (summed per-propellant method, launch cost counted twice): A LOX $43.88/L + LCH4 $57.55/L, B LOX $87.77/L + LCH4 $115.09/L; +1 depot LOX $46.81/L and $93.62/L, LCH4 $61.38/L and $122.76/L. After, the launch cost is charged once against the whole 1,500 t load, 1,807,407 L (1,025,416 L LOX + 781,991 L LCH4). Primary figure, blended (`DERIVED`): A $24.90/L, B $49.80/L; +1 depot A $26.56/L, B $53.11/L. Per-propellant rows kept, with the launch cost split by mass share (LOX 1,170/1,500 = 78.0 %, LCH4 330/1,500 = 22.0 %, `ASSUMED`), so the two shares sum to the launch cost once: A LOX $34.23/L, LCH4 $12.66/L; B LOX $68.46/L, LCH4 $25.32/L; +1 depot A LOX $36.51/L, LCH4 $13.50/L; B LOX $73.02/L, LCH4 $27.01/L. The orbital-load reference rows (100 t; 124 t) are unchanged. Why: launch cost counted twice; Craig Hoenderop's call 14 Dec 2026, 5:09 PM AEDT. **Block 3 references (Rev 1.3, 14 Dec 2026, 5:11 PM AEDT):** the Section 3 "full Starship V3 stack" reference line was checked. No Block 2 source was found, so it is left unchanged and FLAGGED. Why: Block 3 references replaced, Craig Hoenderop 14 Dec 2026, 5:11 PM AEDT.

**Rev 1.1 (14 Dec 2026):** Ship Station load moved to the REPORTED Block 2 current baseline per Craig Hoenderop (reported figures over derived). LOX — full Ship pad-loaded (main + header), Scenario A and Scenario B: 1,187.6 t → 1,170 t. LH2 / Fuel — full Ship tank + 19.4 m³ header, Scenario A and Scenario B, relabelled LCH4: 57.4 t LH2 → 330 t LCH4. Total: Ship Station baseline load 1,500 t (1,170 t LOX + 330 t LCH4), REPORTED, Block 2. Litre and $/L values were not recomputed. The LH2 — vol.-limited main tank (792 m³) 56.1 t rows were not changed.

**Prepared for:** Craig Hoenderop (`Craig, engineer`)  
**Date:** 13 December 2026 (Australia/Melbourne, AEDT)  
**Revision:** Rev 1.3  
*No item in this design is locked without Craig Hoenderop's explicit sign-off.*

---

## 1. Launch-Cost Benchmark Scope Check (`PUBLISHED`)
- **Voyager Technologies FY2025 SEC Form 10-K (filed 10 Mar 2026, Note 21 — SEC EDGAR):** **US$90.0M** all-up customer price for one dedicated Starship launch (Starlab, ~2029). Does **not** disclose whether SpaceX recovers both stages, one stage, or flies expendable.
- **Payload Research (Jan 2024 build model):** **~$90M** per-vehicle manufacturing cost for one full stack (excluding launch ops and recovery), split ~70% Super Heavy booster (~$63M) and ~30% Ship (~$27M) — a *build* split, not a *recovery* split.
- **The Aerospace Corporation (Jones et al., Jun 2026):** Explicitly assumes both Super Heavy and Starship upper stage are recovered and reused 10× (full reuse), using $50M–$100M initial launch/vehicle value plus 20%–35% combined marginal cost per flight. Does not split booster vs. ship recovery cost.
- **Tim Farrar / SpaceX S-1 note (TechCrunch, 26 May 2026):** **Up to US$100M/launch** explicitly models partial reuse — booster refurbished, upper-stage Ship expended/re-manufactured.
- **Recovery split gap (`PUBLISHED` gap):** No published source separates booster recovery/refurbishment cost from ship recovery/refurbishment cost.

---

## 2. Settled Headline Per-Litre Rates (Ship Station 1,500 t Baseline Load, REPORTED, Block 2)
*Numerator: US$90.0M all-up benchmark (`PUBLISHED`). Densities at 1 atm NBP (`PUBLISHED`, NIST WebBook): LOX **1,141 kg/m³**, LCH4 **422 kg/m³**. Denominator: the Ship Station baseline load (`REPORTED`, Block 2) in litres at those densities (`DERIVED`): **LOX 1,025,416 L** (`1,170 t ÷ 1,141 kg/m³` = `1,025.416 m³`; exact 1,025,416.30 L); **LCH4 781,991 L** (`330 t ÷ 422 kg/m³` = `781.991 m³`; exact 781,990.52 L); **total 1,807,407 L** (exact 1,807,406.82 L). The launch cost is charged **once** against this total. Cross-check only (`DERIVED`, not used as the denominator): main + header volumes (`PUBLISHED` / `DERIVED`, no primary source cited) of `1,023 m³` + `17.8 m³` = `1,040.8 m³` LOX and `792 m³` + `19.4 m³` = `811.4 m³` fuel would hold `1,187.55 t` LOX + `342.41 t` LCH4 = `1,529.96 t` (1,530.0 t) at 1 atm NBP. Excludes boil-off and ~$900k/flight ground cryo purchase.*

| Scenario | Launch Cost Numerator | Blended Cost per Litre, all 1,807,407 L (`DERIVED`, primary) | LOX Cost per Litre (78.0 % mass-share allocation, `ASSUMED`; rate `DERIVED`) | LCH4 Cost per Litre (22.0 % mass-share allocation, `ASSUMED`; rate `DERIVED`) |
| --- | --- | --- | --- | --- |
| **Scenario A — Two-Cycle Optimistic (`ASSUMED`, unproven)** | **$45.0M / hit** ($90M ÷ 2 cycles per booster & ship) | **$25/L** (exact **$24.90/L**, 2,490 ¢/L) | **$34/L** (exact **$34.23/L**, 3,423 ¢/L) | **$13/L** (exact **$12.66/L**, 1,266 ¢/L) |
| **Scenario B — Single-Cycle Brutally Honest (zero reuse credit)** | **$90.0M / hit** (1 cycle per booster & ship) | **$50/L** (exact **$49.80/L**, 4,980 ¢/L) | **$68/L** (exact **$68.46/L**, 6,846 ¢/L) | **$25/L** (exact **$25.32/L**, 2,532 ¢/L) |

---

## 3. LOX Denominator Audit & Correction Note
- An initial intermediate pass narrowed the LOX denominator to **108,677 L** (`100 t` orbital delivery + `24 t` landing header = `124,000 kg ÷ 1.141 kg/L`), which produced `$414.07/L` (at $45M) and `$828.15/L` (at $90M).
- Craig disputed `$414.07/L` and required every litre loaded on the Ship on the pad in the denominator (`1,023 m³` main + `17.8 m³` header = **1,040,800 L**):
  - **Scenario A ($45M):** `$45,000,000 ÷ 1,040,800 L` = **US$43.24/L** (**$43/L** rounded).
  - **Scenario B ($90M):** `$90,000,000 ÷ 1,040,800 L` = **US$86.47/L** (**$86/L** rounded).
- **Rev 1.3 denominator (14 Dec 2026):** the denominator is now the litres of the REPORTED Block 2 baseline load at 1 atm NBP, not the tank volume: LOX `1,170,000 kg ÷ 1.141 kg/L` = **1,025,416 L**; LCH4 `330,000 kg ÷ 0.422 kg/L` = **781,991 L**.
  - **Scenario A ($45M), blended (primary, `DERIVED`):** `$45,000,000 ÷ 1,807,407 L` = **US$24.90/L** (exact $24.8975/L). Mass-share allocation (`ASSUMED`): LOX `0.78 × $45,000,000 = $35,100,000 ÷ 1,025,416 L` = **US$34.23/L**; LCH4 `0.22 × $45,000,000 = $9,900,000 ÷ 781,991 L` = **US$12.66/L**. Check: $35,100,000 + $9,900,000 = $45,000,000 (charged once).
  - **Scenario B ($90M), blended (primary, `DERIVED`):** `$90,000,000 ÷ 1,807,407 L` = **US$49.80/L** (exact $49.7951/L). Mass-share allocation (`ASSUMED`): LOX `0.78 × $90,000,000 = $70,200,000 ÷ 1,025,416 L` = **US$68.46/L**; LCH4 `0.22 × $90,000,000 = $19,800,000 ÷ 781,991 L` = **US$25.32/L**. Check: $70,200,000 + $19,800,000 = $90,000,000 (charged once).
  - **+1 depot launch (16 flights over 15 loads, ×16/15):** blended $26.56/L (A) and $53.11/L (B); LOX $36.51/L (A) and $73.02/L (B); LCH4 $13.50/L (A) and $27.01/L (B).
  - *Superseded the same day (double count, launch cost charged once against LOX litres and again against LCH4 litres): LOX $43.88/L and $87.77/L, LCH4 $57.55/L and $115.09/L.*
- *(Reference — full Starship V3 stack pad-liftoff cryo including Super Heavy: `6,374 m³` total cryo = `3,473 m³` LOX + `2,901 m³` LCH4 gives `$7.06/L` across all pad litres / `$12.96/L` on full-stack LOX at $45M, and `$14.12/L` / `$25.91/L` at $90M.)* **FLAGGED (Rev 1.3, 14 Dec 2026, 5:11 PM AEDT):** this line uses V3 (Block 3) full-stack volumes and includes Super Heavy. No Block 2 stack cryo-volume source was found (web search for Block 2 full-stack and Super Heavy Block 2 LOX/LCH4 tank volumes, 14 Dec 2026), so the line is left as-is. It is a reference only and is not used in any Ship Station figure.

---

## 4. Reference Orbital-Delivery-Only & +1 Depot Launch Tables (`DERIVED`)

**Ship Station baseline load: 1,500 t (1,170 t LOX + 330 t LCH4), REPORTED, Block 2.**

### Scenario A — US$45M/Hit Two-Cycle Basis
| Basis (Per US$45M Flight) | Mass & Volume (`DERIVED`) | Cost per Litre (`DERIVED`) | With +1 Depot Launch (16 flt / 15 loads, $720M) |
| --- | --- | --- | --- |
| **Blended — full 1,500 t load (LOX + LCH4), launch cost charged once (primary)** | 1,500 t (1,807,407 L) | **$24.90/L** (2,490 ¢/L) | **$26.56/L** (2,656 ¢/L) |
| **LOX — full Ship pad-loaded (main + header), 78.0 % mass-share allocation (`ASSUMED`)** | 1,170 t (1,025,416 L) | **$34.23/L** (3,423 ¢/L) | **$36.51/L** (3,651 ¢/L) |
| **LOX — orbital load only (100 t)** | 100.0 t (87,642 L) | $513.45/L (51,345 ¢/L) | $547.68/L (54,768 ¢/L) |
| **LOX — orbital load + 24 t landing header** | 124.0 t (108,677 L) | $414.07/L (41,407 ¢/L) | $441.68/L (44,168 ¢/L) |
| **LCH4 — full Ship tank + 19.4 m³ header, 22.0 % mass-share allocation (`ASSUMED`)** | 330 t LCH4 (781,991 L) | **$12.66/L** (1,266 ¢/L) | **$13.50/L** (1,350 ¢/L) |

### Scenario B — US$90M/Hit Single-Cycle Basis
| Basis (Per US$90M Single-Cycle Flight) | Mass & Volume (`DERIVED`) | Cost per Litre (`DERIVED`) | With +1 Depot Launch (16 flt / 15 loads, $1,440M) |
| --- | --- | --- | --- |
| **Blended — full 1,500 t load (LOX + LCH4), launch cost charged once (primary)** | 1,500 t (1,807,407 L) | **$49.80/L** (4,980 ¢/L) | **$53.11/L** (5,311 ¢/L) |
| **LOX — full Ship pad-loaded (main + header), 78.0 % mass-share allocation (`ASSUMED`)** | 1,170 t (1,025,416 L) | **$68.46/L** (6,846 ¢/L) | **$73.02/L** (7,302 ¢/L) |
| **LOX — orbital load only (100 t)** | 100.0 t (87,642 L) | $1,026.90/L (102,690 ¢/L) | $1,095.36/L (109,536 ¢/L) |
| **LOX — orbital load + 24 t landing header** | 124.0 t (108,677 L) | $828.15/L (82,815 ¢/L) | $883.35/L (88,335 ¢/L) |
| **LCH4 — full Ship tank + 19.4 m³ header, 22.0 % mass-share allocation (`ASSUMED`)** | 330 t LCH4 (781,991 L) | **$25.32/L** (2,532 ¢/L) | **$27.01/L** (2,701 ¢/L) |

Litre and $/L values were recomputed in Rev 1.3 on the 1,500 t baseline load (1,025,416 L LOX / 781,991 L LCH4; working in Section 3). The LH2 rows were removed in Rev 1.3 because the Ship Station is LOX/LCH4. The 1,530.0 t tank-volume figure is a DERIVED cross-check only (Section 2 note). The launch cost is charged once against the whole 1,807,407 L (blended rate, primary). The LOX and LCH4 rows split it by mass share (78.0 % / 22.0 %, `ASSUMED`), so the two shares sum to one launch cost. The orbital-load rows (100 t; 124 t) are stand-alone references that charge the whole launch to that LOX quantity, and they are not added to any other row.

## Revision History
- **Rev 1.3 (14 Dec 2026, AEDT):** Litres and $/L recomputed on the 1,500 t baseline load (LOX 1,040,800 → 1,025,416 L, $43.24 → $43.88/L (A), $86.47 → $87.77/L (B); LCH4 811,400 → 781,991 L, $55.46 → $57.55/L (A), $110.92 → $115.09/L (B); +1 depot columns recomputed). LH2 56.1 t rows removed. Title now opens with "Ship Station". See the revision line at the top. Same day, double-count fix: launch cost charged once against the whole 1,500 t load (1,807,407 L). Blended $24.90/L (A) and $49.80/L (B) added as the primary figure. LOX/LCH4 rows moved to a mass-share allocation (ASSUMED): A $43.88 → $34.23 and $57.55 → $12.66; B $87.77 → $68.46 and $115.09 → $25.32; +1 depot columns recomputed. Why: launch cost counted twice; Craig Hoenderop's call 14 Dec 2026, 5:09 PM AEDT. Block 3 check: Section 3 V3 full-stack reference line FLAGGED (no Block 2 source); no figure changed. Why: Block 3 references replaced, Craig Hoenderop 14 Dec 2026, 5:11 PM AEDT.
- **Rev 1.2 (14 Dec 2026):** Local-only revision, not published to GitHub (methane-density mass fix; volume-derived 1,530.0 t). Listed so that the number is not reused.
- **Rev 1.1 (14 Dec 2026):** Ship Station load moved to the REPORTED Block 2 current baseline per Craig Hoenderop (reported figures over derived). LOX — full Ship pad-loaded (main + header), Scenario A and Scenario B: 1,187.6 t → 1,170 t. LH2 / Fuel — full Ship tank + 19.4 m³ header, Scenario A and Scenario B, relabelled LCH4: 57.4 t LH2 → 330 t LCH4. Total: Ship Station baseline load 1,500 t (1,170 t LOX + 330 t LCH4), REPORTED, Block 2. Litre and $/L values were not recomputed. The LH2 — vol.-limited main tank (792 m³) 56.1 t rows were not changed.
- **Rev 1.0 (13 Dec 2026):** Exported verified 2-cycle and 1-cycle tables and LOX denominator correction from the 13 Dec 2026 session.
