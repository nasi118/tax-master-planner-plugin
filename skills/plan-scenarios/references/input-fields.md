# Tax Master Input Fields

Use these keys in `inputs` (Base), `overrides` and `adjustments` (planning columns). Amounts in US dollars. Omitted fields are zero. `get_tax_master_capabilities` returns the authoritative list.

| Area | Field | Meaning / 1040 source |
|---|---|---|
| Wages | `wages` | W-2 box 1 |
| | `medWages`, `ssWages`, `addlMedWh` | Medicare wages (box 5), SS wages of the self-employed (box 3), Additional Medicare Tax withheld |
| | `otherEarned` | Lines 1b–1h |
| | `tips`, `overtime` | Qualified tips and overtime premium (Schedule 1-A) |
| Interest & dividends | `taxableInt`, `taxExemptInt` | Lines 2b, 2a |
| | `ordDiv`, `qualDiv` | Lines 3b, 3a — qualified may not exceed ordinary |
| Retirement | `iraDist`, `pensions` | Taxable IRA distributions (4b), pensions (5b) |
| | `ssBenefits` | Gross Social Security (6a); taxable part computed |
| Capital | `stGain`, `ltGain` | Net short/long-term gain (loss) before carryover |
| | `stCarry`, `ltCarry` | Capital loss carryovers (positive amounts) |
| | `unrecap1250`, `collect28`, `f4797ord`, `gainNotNii` | Special gains |
| Schedule 1 income | `schC`, `schE`, `farm`, `unemployment`, `otherIncome`, `stateRefund`, `alimonyRec`, `eblAddback` | Business, rental/K-1 (after limits), other |
| | `seK1` | Self-employment earnings from K-1s |
| | `niiOther` | Other net investment income (passive, royalties) |
| | `niiExclude` | Interest or dividends that are not investment income, e.g. self-charged interest on a loan to a nonpassive S corporation (Reg. §1.1411-4(g)(5)) |
| | `gainNotNii` | §1231 or capital gain from an active trade or business (not investment income) |
| Adjustments | `hsa`, `sepIra`, `seHealth`, `iraDed`, `studentLoan`, `educator`, `earlyPenalty`, `alimonyPaid`, `otherAdj` | Schedule 1 Part II |
| Itemized | `medical`, `stateTax`, `realEstateTax`, `persPropTax`, `mortgageInt`, `invInt`, `charityCash`, `charityNoncash`, `casualty`, `otherItemized` | Schedule A before limits; `forceItemize: 1` to itemize anyway |
| Deductions | `carLoanInt` | Qualified car loan interest (Schedule 1-A) |
| QBI | `qbiDed` (null = calculate), `qbiCarry`, `reitPtp` | Pass `qbiItems` (top level, next to `inputs`) for per-business QBI, W-2 wages, UBIA and SSTB detail |
| Credits | `ctcKids`, `odcDeps` | Counts of qualifying children / other dependents |
| | `ftc`, `childCare`, `education`, `otherNonref`, `amtCredit` | Credits and prior-year minimum tax credit |
| AMT | `isoSpread`, `pabInt`, `otherAmtAdj`, `amtGainAdj` | Form 6251 items |
| Other taxes | `otherTax` | Schedule 2 other |
| Payments | `wh`, `whOther`, `estimates`, `extension`, `otherPayments` | Withholding and payments |

Also pass at the top level: `year` (2025/2026), `status` (single, mfj, mfs, hoh, qss), `seniors` (0–2), `blind` (0–2).

Passive activity limits, at-risk, the rental special allowance and capital transaction netting by lot are computed only from a full `client` record (module rows). With simple inputs, enter `schE` after limits and state that as an assumption.
