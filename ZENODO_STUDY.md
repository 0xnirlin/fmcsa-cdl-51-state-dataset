# 2025-2026 U.S. 51-Jurisdiction AAMVA Modernized (11M/12M) vs. Legacy CDL Skills & Air-Brake Rule Matrix

**Version:** 2026.1  
**Date:** 2026-12-14  
**Author / Compiler:** CDLBlitz Regulatory Research (`support@cdlblitz.com`)  
**License:** Creative Commons Attribution 4.0 International (`CC-BY-4.0`)  
**Canonical Web Reference:** [https://cdlblitz.com/modernized-vs-legacy/](https://cdlblitz.com/modernized-vs-legacy/)  
**Interactive Directory:** [https://cdlblitz.com/states/](https://cdlblitz.com/states/)

---

## Zenodo Deposit Metadata (For Upload Form)

- **Upload Type:** Dataset / Working Paper
- **Title:** `2025-2026 U.S. 51-Jurisdiction AAMVA Modernized (11M/12M) vs. Legacy CDL Skills & Air-Brake Rule Matrix`
- **License:** `cc-by-4.0`
- **Keywords:** `CDL`, `FMCSA`, `AAMVA Modernized 11M 12M`, `Air Brakes`, `49 CFR 383`, `49 CFR 393.51`, `Commercial Driver License`, `Transportation Safety`
- **Related Identifier (`isSupplementTo`):** `https://cdlblitz.com/modernized-vs-legacy/`

---

## Abstract

State Driver Licensing Agencies (SDLAs) across the United States have undertaken a multi-year transition from the traditional AAMVA Commercial Driver's License (CDL) Skills Test (Sections 11 and 12) to the Modernized CDL Skills Test (Sections 11M and 12M). Because states operate on staggered implementation schedules and retain specific statutory or manual variances, commercial driver candidates and training schools face recurring ambiguity on four high-consequence grading thresholds: (1) low-air pressure warning activation floors (`55 PSI` under `49 CFR § 393.51(c)(2)` vs. `60 PSI` in legacy state manuals), (2) mandatory 60-second static unapplied air-leakage checks, (3) permitted use of unmarked Vehicle Inspection memory aids, and (4) basic vehicle control maneuvers (Modernized 12M-1 through 12M-4 vs. Legacy Sight/Blind Parallel Park and 90-degree Alley Dock). This dataset codifies verified 2025-2026 rules across all 50 U.S. states and the District of Columbia (`n = 51`), documenting **42 Modernized**, **4 Hybrid**, and **5 Legacy** jurisdictions.

---

## 1. Regulatory Scope & Federal Baseline

Federal minimum CDL knowledge and skills standards are established under `49 CFR Part 383` (specifically `§ 383.111` for required knowledge areas, `§ 383.113` for required skills, and `§ 383.133` governing testing administration and English-only interpreter prohibitions during skills evaluations). Equipment performance benchmarks for air-braked commercial motor vehicles, including the low-pressure warning device floor (`>= 55 PSI` or one-half of compressor governor cut-out pressure) and spring-brake automatic application (`20-45 PSI`), are codified in `49 CFR § 393.51` and `§ 393.43(d)`.

While AAMVA's Modernized CDL Skills Test reduces redundant under-hood parts in Section 11M and replaces Legacy Parallel Park and 90-degree Alley Dock with Forward Stop (`12M-1`), Straight-Line Backing (`12M-2`), Forward Offset Tracking (`12M-3`), and Reverse Offset Backing (`12M-4`), federal law permits individual SDLAs to maintain legacy protocols, mixed site-by-site rollouts, or supplemental state rules.

---

## 2. Methodology & Data Harmonization

Each jurisdiction record (`code`, `slug`, `name`) captures nine operational attributes extracted from state commercial driver manuals, SDLA bulletins, and AAMVA checklist revisions:

1. **`adoption` & `defaultExamMode` (`modernized | hybrid | legacy`):** Classifies statewide adoption. Notable verified transitions include Pennsylvania (`Aug 28, 2023`), Illinois and Texas (`Sept 1, 2024`), Oklahoma (`March 27, 2025` via Service Oklahoma), and Alabama (`July 2025`), alongside October 2025 AAMVA checklist updates adding u-bolts (`11M.5.2`) and tandem release checks (`11M.5.3`) documented in Michigan (`CSTIMS`) and Wisconsin (`WisDOT`).
2. **Hybrid Split Sites (`AZ`, `CA`, `CO`, `NJ`):** California illustrates intra-state divergence, administering Modernized 11M/12M at 22 of 25 DMV CDL test offices while preserving Legacy Section 11/12 at 3 sites (including Santa Teresa / San Jose), alongside a `60 PSI` low-air warning floor, mandatory static leak test, mandatory wheel chocks, 15 behind-the-wheel hours, and a 3-attempt CLP cap.
3. **Confirmed Legacy Retention (`AK`, `KY`, `LA`, `NH`, `NY`):** New York (`CDL-10 rev. 11/25`) enforces Form A/B/C/Full with a `60 PSI` low-air warning threshold, belts, slack adjusters, drive shaft, and exhaust items, while still permitting a clean Section 11.7 zone diagram and opting into the School Bus K-Waiver.
4. **State-Specific Timing & Language Overrides:** Ohio BMV enforces a strict `30-minute` time limit on the Vehicle Inspection test. Florida (`effective Feb 6, 2026`) and Texas (`49 CFR § 383.133`) strictly enforce English-only knowledge and skills testing.
5. **Under-the-Hood School Bus K-Waiver:** Fifteen jurisdictions in the dataset opt into the FMCSA School Bus under-the-hood engine-compartment inspection waiver (applying a `K` intrastate restriction where applicable).

---

## 3. Quantitative Summary Across 51 Jurisdictions

| Metric | Modernized (`11M/12M`) | Hybrid (`11/12` & `11M/12M`) | Legacy (`Sec 11/12`) | Total (`n = 51`) |
| :--- | :---: | :---: | :---: | :---: |
| **Jurisdictions** | **42** | **4** (`AZ, CA, CO, NJ`) | **5** (`AK, KY, LA, NH, NY`) | **51** |
| **Low-Air Warning = 55 PSI** | 42 | 3 (`AZ, CO, NJ`) | 0 | **45 (88.2%)** |
| **Low-Air Warning = 60 PSI** | 0 | 1 (`CA`) | 5 (`AK, KY, LA, NH, NY`) | **6 (11.8%)** |
| **Static Leak Test Required** | 0 | 1 (`CA`) | 5 | **6 (11.8%)** |
| **Wheel Chocks Mandatory** | 1 (`WA`) | 1 (`CA`) | 0 | **2 (3.9%)** |
| **Memory Aid Allowed** | 42 | 4 | 1 (`NY` Sec 11.7) | **47 (92.2%)** |
| **School Bus K-Waiver Opt-In** | 14 | 0 | 1 (`NY`) | **15 (29.4%)** |
| **Timed Pre-Trip Limit** | 1 (`OH`, 30 min) | 0 | 0 | **1 (2.0%)** |

---

## 4. Complete 51-Jurisdiction Reference Matrix

| Code | Jurisdiction | Adoption | Default Mode | Low-Air PSI | Static Leak | Chocks | Memory Aid | Time Limit | Bus K-Waiver | Written Special | Key Operational Notes |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| `AL` | Alabama | `modernized` | `modernized` | 55 PSI | No | Standard | Allowed | Untimed | No | - | Transitioned to Modernized Section 11M/12M in July 2025 statewide. |
| `AK` | Alaska | `legacy` | `legacy` | 60 PSI | Yes | Standard | No | Untimed | No | - | Flagged as Legacy / late transition — confirm Section 11 vs 11M with your local Alaska DMV office. |
| `AZ` | Arizona | `hybrid` | `modernized` | 55 PSI | No | Standard | Allowed | Untimed | No | - | HYBRID: ADOT MVD and 3rd-party sites run BOTH Traditional (11/12) and Modernized (11M/12M). Verify your scheduled pad. |
| `AR` | Arkansas | `modernized` | `modernized` | 55 PSI | No | Standard | Allowed | Untimed | No | - | Uses AAMVA Modernized 11M/12M skills checklists at Arkansas State Police testing sites. |
| `CA` | California | `hybrid` | `modernized` | 60 PSI | Yes | Mandatory | Allowed | Untimed | No | state-specials | HYBRID: 22 of 25 DMV CDL sites use Modernized 11M/12M; 3 sites (* incl. Santa Teresa/San Jose) use Legacy. Mandatory 15 hrs BTW & 3-attempt CLP cap. |
| `CO` | Colorado | `hybrid` | `modernized` | 55 PSI | No | Standard | Allowed | Untimed | No | - | HYBRID: Official Colorado manual publishes both Sections 11/12 and 11M/12M. Confirm version with your 3rd-party tester. |
| `CT` | Connecticut | `modernized` | `modernized` | 55 PSI | No | Standard | Allowed | Untimed | No | - | Follows AAMVA Modernized 11M/12M format with unmarked checklist permitted during inspection. |
| `DE` | Delaware | `modernized` | `modernized` | 55 PSI | No | Standard | Allowed | Untimed | No | - | Uses AAMVA Modernized 11M/12M streamlined Vehicle Inspection and 4-maneuver Backing suite. |
| `DC` | District of Columbia | `modernized` | `modernized` | 55 PSI | No | Standard | Allowed | Untimed | No | - | DC DMV skills exams follow federal AAMVA Modernized 11M/12M criteria. |
| `FL` | Florida | `modernized` | `modernized` | 55 PSI | No | Standard | Allowed | Untimed | Yes | state-specials | FLHSMV Modernized 11M/12M across heavy 3rd-party tester network; opts into School Bus Under-the-Hood K-Waiver. Florida enforces English-only CDL knowledge and skills testing effective Feb 6, 2026 (no interpreters or translated exam screens). |
| `GA` | Georgia | `modernized` | `modernized` | 55 PSI | No | Standard | Allowed | Untimed | Yes | - | 100% statewide Modernized 11M/12M transition complete via GA DDS; strict 4-part air-brake auto-fail grading. |
| `HI` | Hawaii | `modernized` | `modernized` | 55 PSI | No | Standard | Allowed | Untimed | No | - | County CDL examiners follow AAMVA Modernized 11M/12M criteria; verify island scheduling rules early. |
| `ID` | Idaho | `modernized` | `modernized` | 55 PSI | No | Standard | Allowed | Untimed | No | - | ITD third-party skills examiners administer the Modernized 11M/12M format. |
| `IL` | Illinois | `modernized` | `modernized` | 55 PSI | No | Standard | Allowed | Untimed | Yes | - | Modernized statewide Sept 1, 2024 via IL Secretary of State. Parallel park replaced by 4 Modernized 12M maneuvers. |
| `IN` | Indiana | `modernized` | `modernized` | 55 PSI | No | Standard | Allowed | Untimed | Yes | - | Indiana BMV third-party testing pads use Modernized Section 11M/12M. |
| `IA` | Iowa | `modernized` | `modernized` | 55 PSI | No | Standard | Allowed | Untimed | Yes | - | Iowa DOT administers Modernized 11M/12M with unmarked AAMVA checklist allowed. |
| `KS` | Kansas | `modernized` | `modernized` | 55 PSI | No | Standard | Allowed | Untimed | No | - | Kansas DMV skills testing follows AAMVA Modernized 11M/12M checklists. |
| `KY` | Kentucky | `legacy` | `legacy` | 60 PSI | Yes | Standard | No | Untimed | No | - | Flagged as Legacy / late transition — drill Legacy Form A/B/C/Full (belts, slack adjusters, 60 PSI) and verify KSP testing site. |
| `LA` | Louisiana | `legacy` | `legacy` | 60 PSI | Yes | Standard | No | Untimed | No | - | Flagged as Legacy / late transition — prepare for Legacy Section 11/12 including Parallel/Alley Dock and 60 PSI warning threshold. |
| `ME` | Maine | `modernized` | `modernized` | 55 PSI | No | Standard | Allowed | Untimed | No | - | Maine BMV uses Modernized 11M/12M skills exam standards. |
| `MD` | Maryland | `modernized` | `modernized` | 55 PSI | No | Standard | Allowed | Untimed | No | - | Original FMCSA/AAMVA 2022 Modernization pilot state; MVA runs Modernized 11M/12M. |
| `MA` | Massachusetts | `modernized` | `modernized` | 55 PSI | No | Standard | Allowed | Untimed | No | - | MassDOT RMV administers Modernized 11M/12M checklists; sponsor requirement applies for road test. |
| `MI` | Michigan | `modernized` | `modernized` | 55 PSI | No | Standard | Allowed | Untimed | Yes | - | MDOS CARS digital CSTIMS score sheets use Modernized 11M/12M including Oct 2025 u-bolts & tandem release checks. |
| `MN` | Minnesota | `modernized` | `modernized` | 55 PSI | No | Standard | Allowed | Untimed | No | - | Minnesota DVS uses AAMVA Modernized 11M/12M skills checklists. |
| `MS` | Mississippi | `modernized` | `modernized` | 55 PSI | No | Standard | Allowed | Untimed | No | - | Mississippi DPS administers Modernized 11M/12M exams. |
| `MO` | Missouri | `modernized` | `modernized` | 55 PSI | No | Standard | Allowed | Untimed | Yes | - | Missouri State Highway Patrol & 3rd-party sites run Modernized 11M/12M. |
| `MT` | Montana | `modernized` | `modernized` | 55 PSI | No | Standard | Allowed | Untimed | No | - | Montana MVD uses Modernized 11M/12M skills format. |
| `NE` | Nebraska | `modernized` | `modernized` | 55 PSI | No | Standard | Allowed | Untimed | No | - | Nebraska DMV runs AAMVA Modernized 11M/12M statewide. |
| `NV` | Nevada | `modernized` | `modernized` | 55 PSI | No | Standard | Allowed | Untimed | No | - | Nevada DMV administers Modernized 11M/12M skills exams. |
| `NH` | New Hampshire | `legacy` | `legacy` | 60 PSI | Yes | Standard | No | Untimed | No | - | Early pilot participant but flagged mixed/legacy in 2026 national tracking — confirm Sec 11 vs 11M with NH DMV before exam day. |
| `NJ` | New Jersey | `hybrid` | `modernized` | 55 PSI | No | Standard | Allowed | Untimed | No | - | HYBRID: NJMVC announced 11M/12M adoption but site rollout remains mixed — confirm Modernized vs Legacy for your assigned pad. |
| `NM` | New Mexico | `modernized` | `modernized` | 55 PSI | No | Standard | Allowed | Untimed | No | - | New Mexico MVD third-party examiners use Modernized 11M/12M. |
| `NY` | New York | `legacy` | `legacy` | 60 PSI | Yes | Standard | Allowed | Untimed | Yes | state-specials | CONFIRMED LEGACY (CDL-10 rev. 11/25): Uses Form A/B/C/Full, 60 PSI low-air warning, belts, slack adjusters, drive shaft & exhaust. Clean Sec 11.7 zone diagram permitted. Opts into School Bus K-Waiver; NY M/W endorsements. |
| `NC` | North Carolina | `modernized` | `modernized` | 55 PSI | No | Standard | Allowed | Untimed | Yes | - | NCDOT phased rollout complete across DMV & college 3rd-party sites; electronic FMCSA Medical Registry required (no paper MCSA-5876). |
| `ND` | North Dakota | `modernized` | `modernized` | 55 PSI | No | Standard | Allowed | Untimed | No | - | NDDOT uses Modernized Section 11M/12M statewide. |
| `OH` | Ohio | `modernized` | `modernized` | 55 PSI | No | Standard | Allowed | 30m | Yes | - | STRICT 30-MINUTE TIME LIMIT enforced on Ohio BMV Vehicle Inspection test! Uses Modernized 11M/12M statewide. |
| `OK` | Oklahoma | `modernized` | `modernized` | 55 PSI | No | Standard | Allowed | Untimed | No | - | Service Oklahoma launched AAMVA Modernized Section 11M/12M statewide on March 27, 2025 (unmarked memory aid permitted, 55 PSI low-air warning threshold). |
| `OR` | Oregon | `modernized` | `modernized` | 55 PSI | No | Standard | Allowed | Untimed | No | - | Oregon DMV third-party examiners administer Modernized 11M/12M. |
| `PA` | Pennsylvania | `modernized` | `modernized` | 55 PSI | No | Standard | Allowed | Untimed | Yes | - | Clean 100% statewide Modernized 11M/12M cutover Aug 28, 2023 across all PennDOT & 3rd-party sites. Opts into School Bus K-Waiver. |
| `RI` | Rhode Island | `modernized` | `modernized` | 55 PSI | No | Standard | Allowed | Untimed | No | - | RI DMV administers Modernized 11M/12M skills exams. |
| `SC` | South Carolina | `modernized` | `modernized` | 55 PSI | No | Standard | Allowed | Untimed | No | - | SCDMV and certified third-party pads run Modernized 11M/12M. |
| `SD` | South Dakota | `modernized` | `modernized` | 55 PSI | No | Standard | Allowed | Untimed | No | - | South Dakota DPS runs Modernized 11M/12M statewide. |
| `TN` | Tennessee | `modernized` | `modernized` | 55 PSI | No | Standard | Allowed | Untimed | Yes | - | Tennessee Dept. of Safety administers Modernized 11M/12M; opts into School Bus K-Waiver. |
| `TX` | Texas | `modernized` | `modernized` | 55 PSI | No | Standard | Allowed | Untimed | Yes | state-specials | Modernized 11M/12M statewide since Sept 1, 2024 (verify if testing at small rural DPS holdouts like Del Rio or Wichita Falls). MUST pass TX Section 14 Special Requirements written test FIRST. Opts into School Bus K-Waiver. Texas enforces English proficiency during CDL skills testing per 49 CFR § 383.133 (English-only knowledge & skills administration). |
| `UT` | Utah | `modernized` | `modernized` | 55 PSI | No | Standard | Allowed | Untimed | No | - | Utah DLD uses Modernized 11M/12M skills checklists. |
| `VT` | Vermont | `modernized` | `modernized` | 55 PSI | No | Standard | Allowed | Untimed | No | - | Vermont DMV uses Modernized 11M/12M skills criteria. |
| `VA` | Virginia | `modernized` | `modernized` | 55 PSI | No | Standard | Allowed | Untimed | Yes | - | Original FMCSA/AAMVA 2022 pilot state; Virginia DMV administers Modernized 11M/12M statewide. |
| `WA` | Washington | `modernized` | `modernized` | 55 PSI | No | Mandatory | Allowed | Untimed | No | - | WA DOL uses verbatim AAMVA Section 11M/12M supplement with strict 3-points-of-contact and wheel-chock enforcement. |
| `WV` | West Virginia | `modernized` | `modernized` | 55 PSI | No | Standard | Allowed | Untimed | No | - | WV DMV skills examiners administer Modernized 11M/12M. |
| `WI` | Wisconsin | `modernized` | `modernized` | 55 PSI | No | Standard | Allowed | Untimed | Yes | - | WisDOT publishes the Oct 2025 AAMVA checklist revision (u-bolts & tandem release included). Unmarked checklist permitted. |
| `WY` | Wyoming | `modernized` | `modernized` | 55 PSI | No | Standard | Allowed | Untimed | No | - | WYDOT administers Modernized 11M/12M skills exams. |

---

## 5. Limitations & Mandatory Regulatory Disclaimer (`49 CFR § 380.703`)

This matrix reflects documented 2025-2026 SDLA policies and AAMVA modernization tracking. Third-party testing pads in transitioning states (including rural sites in large states such as Texas) and Hybrid states (`AZ`, `CA`, `CO`, `NJ`) can operate site-level schedule exceptions. Candidates and fleet compliance instructors should confirm the exact exam checklist version with their scheduled testing site prior to testing.

**Non-TPR ELDT Notice:** This publication and the accompanying dataset are compiled for independent educational research and exam preparation reference only. Neither this record nor CDLBlitz is an FMCSA Training Provider Registry (TPR) registered Entry-Level Driver Training (ELDT) provider (`49 CFR § 380.703`), nor is this work affiliated with, endorsed by, or sponsored by the FMCSA, U.S. DOT, AAMVA, or any State DMV/SDLA.

---

## 6. Data Availability & Citation

Machine-readable exports (`cdl_51_states_2026.csv` and `cdl_51_states_2026.json`) and interactive state-by-state simulator calibrations are maintained at:
- Comparison Matrix: [https://cdlblitz.com/modernized-vs-legacy/](https://cdlblitz.com/modernized-vs-legacy/)
- State Rules Directory: [https://cdlblitz.com/states/](https://cdlblitz.com/states/)
