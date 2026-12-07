# Review Checklist (beyond the engine)

The engine recomputes the return and flags its own diagnostics. These points need a reviewer's judgment.

## A. File integrity
- Tax year, filing status and household facts consistent across tabs and with the prior-year return
- Base reflects facts with no planning; each column changes only what its name says
- Assumptions listed; every zero that should not be zero questioned (the engine treats missing as zero)

## B. Source tie-out
- W-2s, 1099s and K-1s tie to inputs by box; passive/nonpassive character matches participation facts
- Prior-year carryovers (capital loss, QBI loss, passive suspended losses, charitable, AMT credit) tie to the prior return

## C. Eligibility and elections the engine assumes
- HSA: 12 months of HDHP coverage, no disqualifying coverage
- Retirement plans: plan adopted and funded by the deadline; deferral elections timely
- Grouping elections, real estate professional hours, material participation documentation
- S election, PTET election, §1202 holding period, QOF timing, installment-sale eligibility
- Schedule 1-A deductions (tips, overtime, car loan interest, senior): eligibility and reporting

## D. Passive activities (high-error area)
- Each activity tracked separately: allowed, suspended, carryforward
- Suspended losses released only on a full taxable disposition
- Carryforward out of this year matches what next year will pick up

## E. Charitable
- Substantiation, qualified appraisal for noncash gifts above thresholds, AGI-limit ordering, carryforward
- DAF bunching: model the following year too

## F. Payments and penalties
- Safe harbor (100% / 110% of prior-year tax, 90% of current) and Form 2210 exposure

## G. Authority and communication
- Each non-obvious position cites authority; TY2025–2026 parameters confirmed against final forms
- Client-facing figures match the engine result; language states assumptions and that figures are estimates
