# Case Builder

All cases are fictional. Compute every answer with the Tax Master engine.

## Level 1 — First season
- Simple inputs: single or MFJ, `wages`, `taxableInt`, `ordDiv`/`qualDiv`, `ctcKids`, `wh`
- Teach: income types, AGI, standard vs itemized, bracket math, withholding vs balance due
- Planning column: lever `hsa` or `sepIra`; compare the saving with amount × marginal rate

## Level 2 — Experienced preparer
- Start from `demo: "rivera"` (TY2025: two W-2s, Schedule C design business, rental condo, partnership K-1, itemized deductions)
- Teach: capital netting, SE tax and its half deduction, QBI below the threshold, passive rental with active participation, SALT cap, NIIT just over the threshold, estimated-tax safe harbor
- Planning columns: `sepIraMax`; `dafBunching`; next-year projection (`growth: 0.03`, `year: 2026`)

## Level 3 — Reviewer-in-training
- Start from `demo: "doe"` (TY2026: executive equity with ISO spread, rental HoldCo, large SALT, high income)
- Teach: AMT from ISO spread and its interaction with strategies, SALT phase-down above the MAGI threshold, 2026 itemized-deduction limit, NIIT, Additional Medicare Tax, charitable AGI limits
- Planning columns: `dafBunching` vs `appreciatedStock`; `rothConversion` in an AMT year; `nqdcDeferral`

## Planted errors for review drills (pick 3–6)
- Qualified dividends entered above ordinary dividends (engine refuses — teaches input validation)
- Capital loss carryover omitted (`ltCarry` 0)
- Rental entered on `schE` before passive limits instead of after
- Estimated payment for Q4 missing from `estimates`
- `forceItemize` set when the standard deduction is larger
- Wrong filing status (mfs instead of mfj) or a dependent counted in `ctcKids` who is 17
- `seniors` omitted for a taxpayer who is 65
