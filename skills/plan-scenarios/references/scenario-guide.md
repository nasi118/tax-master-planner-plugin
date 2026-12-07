# Scenario Guide

Pick strategies that fit the facts. Keys are from `list_planning_strategies`; amounts are optional (library defaults apply).

| Facts that suggest it | Strategy key / lever | Watch for |
|---|---|---|
| Self-employment income (Schedule C or K-1 SE) | `maxSolo401k`, `sepIraMax`, lever `sepIra` | No SE income → no contribution base (engine flags it) |
| HDHP coverage | `hsaMax`, lever `hsa` | Confirm 12 months of eligibility |
| Bracket headroom in Base, retirement assets | `rothConversion` sized to the engine's headroom figure | NIIT MAGI, IRMAA, SS taxation |
| Age 70½+ with IRA and charitable intent | `qcd` | Reduces AGI; not also deducted on Schedule A |
| High W-2 executive with deferral plan | `nqdcDeferral` | §409A elections made in the prior year |
| Charitable giving near the standard deduction | `dafBunching`, lever `charity` | Model the following year too; 2026 0.5% floor and non-itemizer deduction |
| Appreciated securities and cash gifts | `appreciatedStock` | 30% AGI limit for capital-gain property |
| Unrealized losses / gains | `taxLossHarvest`, lever `harvest`; `gainHarvest` | Wash sales; 0% LTCG band |
| Large realized gain | `qofDeferral`, `installmentSale`, `qsbsExclusion` | Eligibility and holding periods |
| Profitable sole proprietorship | `scorpElection` (or the app's S corporation analysis) | Reasonable compensation; QBI W-2 limit |
| Taxable interest in high bracket | `muniShift` | State tax and yield difference |
| Disaster-area loss | `disasterCasualty` | Federally declared disaster requirement |
| Education saving | `frontLoad529` | Gift-tax five-year election (no 1040 effect) |
| Next-year view | column with `growth: 0.03` and `year: 2026` | TY2026 parameters only |
| Cash-flow question | lever `extraEst` | Changes payments, not tax |

Put combinations in their own column, next to the single-strategy columns, so the interaction is visible.
