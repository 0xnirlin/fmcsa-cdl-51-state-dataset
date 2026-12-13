# U.S. 51-Jurisdiction CDL Exam Rules & Air-Brake PSI Dataset (2025-2026)
Open CC-BY-4.0 dataset comparing [AAMVA Modernized (11M/12M) vs. Legacy CDL skills standards](https://cdlblitz.com/modernized-vs-legacy/) across all 50 states and D.C., powering the [CDLBlitz 51-Jurisdiction CDL Rules Directory](https://cdlblitz.com/states/).

## National Snapshot (51 Jurisdictions)

| Dimension | Count | Breakdown |
| :--- | :---: | :--- |
| **AAMVA Modernized (11M/12M)** | **42** | 41 baseline jurisdictions + Oklahoma statewide launch March 27, 2025 |
| **Hybrid (Site-Dependent)** | **4** | `AZ`, `CA` (22/25 DMV sites Modernized; 3 Legacy), `CO`, `NJ` |
| **Legacy (Section 11/12)** | **5** | `AK`, `KY`, `LA`, `NH`, `NY` (`CDL-10 rev. 11/25`) |
| **Low-Air Warning Threshold** | **45 vs. 6** | 45 jurisdictions at **55 PSI** (federal 49 CFR § 393.51 floor); 6 at **60 PSI** (`AK`, `CA`, `KY`, `LA`, `NH`, `NY`) |
| **Static Leak Test Required** | **6** | `AK`, `CA`, `KY`, `LA`, `NH`, `NY` |
| **Wheel Chocks Mandatory** | **2** | `CA`, `WA` (explicit state manual mandate) |
| **Unmarked Memory Aid Allowed** | **47** | All 42 Modernized + 4 Hybrid + `NY` (clean Sec 11.7 zone diagram); 4 disallowed (`AK`, `KY`, `LA`, `NH`) |
| **Timed Pre-Trip Inspection** | **1** | `OH` (strict 30-minute Ohio BMV Vehicle Inspection limit) |
| **School Bus K-Waiver Opt-In** | **15** | `FL`, `GA`, `IL`, `IN`, `IA`, `MI`, `MO`, `NY`, `NC`, `OH`, `PA`, `TN`, `TX`, `VA`, `WI` |
| **English-Only Skills Flagged** | **2** | `FL` (effective Feb 6, 2026), `TX` (`49 CFR § 383.133`) |

## Methodology & Synchronization

1. **Primary Source:** Extracted directly from CDLBlitz's typed jurisdiction configuration (`src/config/states.ts`) and cross-checked against state SDLA/DMV manuals and 49 CFR Parts 383 and 393.
2. **March 2025 Oklahoma Sync:** Service Oklahoma implemented AAMVA Modernized Sections 11M/12M statewide on March 27, 2025 (unmarked memory aid permitted, 55 PSI low-air warning threshold), updating the national distribution from 41M/4H/6L to **42 Modernized / 4 Hybrid / 5 Legacy**.
3. **Hybrid State Rule:** Hybrid jurisdictions (`AZ`, `CA`, `CO`, `NJ`) operate both Legacy (11/12) and Modernized (11M/12M) pads across state DMV and third-party testing centers. Candidates must confirm the active checklist for their assigned test location.

## Files Included

- `cdl_51_states_2026.csv` — Flat 14-column tabular export (51 rows + header)
- `cdl_51_states_2026.json` — Structured JSON with summary aggregates and metadata
- `ZENODO_STUDY.md` — Academic reference manuscript formatted for CERN Zenodo DOI deposit
- `hf-space/` — Standalone static Hugging Face Space (*51-State CDL Exam Rule & PSI Checker*)
- `LICENSE` — CC-BY-4.0 open data license

## Complete 51-Jurisdiction CDL Matrix (2025-2026)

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

## Citation

```bibtex
@dataset{cdlblitz_2026_51states,
  author       = {CDLBlitz Research},
  title        = {2025-2026 U.S. 51-Jurisdiction AAMVA Modernized (11M/12M) vs. Legacy CDL Skills & Air-Brake Rule Matrix},
  year         = {2026},
  version      = {2026.1},
  publisher    = {CDLBlitz},
  license      = {CC-BY-4.0},
  url          = {https://cdlblitz.com/modernized-vs-legacy/}
}
```

## Regulatory & Non-TPR Disclaimer (49 CFR § 380.703)

> Independent study and exam preparation reference dataset. CDLBlitz is **not** an FMCSA Training Provider Registry (TPR) registered Entry-Level Driver Training (ELDT) provider under `49 CFR § 380.703`; completing drills or reviewing data here does not satisfy federal ELDT certification requirements. Not affiliated with, endorsed by, or sponsored by the FMCSA, U.S. DOT, AAMVA, or any State DMV/SDLA. State third-party testing sites may apply local scheduling or version overrides; confirm requirements with your testing office before exam day.
