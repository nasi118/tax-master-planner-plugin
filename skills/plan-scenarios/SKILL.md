---
name: plan-scenarios
description: >
  This skill should be used when the user asks to "run a tax projection",
  "model tax scenarios", "compare planning options", "build a 1040 walk",
  "what if the client does a Roth conversion / maxes the 401(k) / bunches charity",
  "project TY2024 through TY2027 tax", "show the Rivera / Doe demo", or uploads a Form 1040 / prior-year return,
  or asks for a client report or planning letter. Runs the Tax Master engine:
  a Base column plus up to five planning columns, shown in the interactive planner view.
metadata:
  version: "0.6.0"
---

# Plan Scenarios

Produce individual federal income tax projections for TY2024 through TY2027 with the **Tax Master** engine (connector tools `plan_client`, `list_planning_strategies`, `get_demo_client`, `calculate_federal_tax`, `calculate_estimated_payments`, and Bizora's `tax-research` tool for citations). `plan_client` opens the interactive planner view in the chat: summary cards, tax composition, headroom and thresholds, insights, the Form 1040 walk, and a scenario builder the user can edit and recalculate.

## Core rules

1. **The engine does all arithmetic.** Never compute tax, brackets, phase-outs or deltas yourself. Quote the tool results. If the Tax Master tools are unavailable, say so plainly and ask whether to continue with a manual estimate run in code and labeled "unverified – not from Tax Master".
2. **How columns work.** Column 1 is **Base** — the status quo from the facts given. Each planning column is Base plus its own changes only: strategies, quick levers, typed overrides (exact amounts), adjustments (amounts added to Base), or growth for a next-year projection. Name each column for what it changes. Up to five planning columns.
3. **Never invent facts.** A missing amount is zero in the engine, so list every assumption. Ask only for facts that change the answer and cannot be assumed: tax year, filing status, ages 65+ (affects the senior deduction and standard deduction), dependents.
4. **Data.** Use fictional or de-identified facts unless the user confirms their deployment is approved for client data. Never send names, SSNs or addresses.
5. **Checks come first.** Every result has `checks`. If `checks.allTie` is false, say so first and do not rely on the figures. Raise every flag in `checks.flags` as an item to confirm, with its cite. Fix flagged inputs from the source documents when you can (for example, enter W-2 box 5 Medicare wages) and run again.
6. **Free tier.** Without a trial link, the Tax Master connector runs only the Rivera and Doe demos, and planning columns on a demo accept library strategies, levers and growth. Own figures (inputs, client records, Form 1040 import, calculate_federal_tax, calculate_estimated_payments) and column overrides or adjustments return the trial message: say so plainly and offer the demo version.

## Workflow

### 1. Choose the source
- **Demo:** `plan_client` with `demo: "rivera"` (TY2025 training household: W-2s, Schedule C, rental, K-1) or `demo: "doe"` (TY2026 high-net-worth executive: ISOs, AMT, rental HoldCo, SALT phase-down).
- **Simple facts:** `year`, `status`, `inputs` keyed by Tax Master field names. Map facts with `references/input-fields.md`. Pass `seniors` for taxpayers 65+.
- **Full client record:** `client` (the app's export format; call `get_demo_client` to see the shape) when the user has module-level detail such as passive activities by property, capital transactions or K-1s.
- **Form 1040 uploaded (PDF or image):** read every amount on the return yourself, by printed line label (1a, 1z, 2b, 3a, 3b, 7, 8, 9 … 37), and call `import_form_1040` with `taxYear`, `filingStatus`, `lines`, dependents (placeholder names like "Child 1"), and a `clientLabel` placeholder (e.g. "Client A") unless the user confirms client data is approved. Never send names, SSNs or addresses.
  - If `failedChecks` lists lines, re-read those lines from the return and import again. Tell the user which amounts you corrected.
  - Report `recomputed.differences` (lines where Tax Master's calculation differs from the form) as review points.
  - Then call `plan_client` with `{ client: <returned client> }` and planning columns. For a TY2025 return, add a next-year column (`year: 2026`, `growth: 0.03`) by default.
  - Schedules (C, D, E, 1) improve accuracy: if the PDF includes them, mention which amounts were summarized on the 1040 only.

### 2. Pick planning columns
If the user named scenarios, model those. Otherwise call `list_planning_strategies` and propose up to four that fit the facts using `references/scenario-guide.md`, then run them without waiting for approval. Use strategy keys (e.g. `rothConversion`, `dafBunching`, `maxSolo401k`, `scorpElection`) or levers (`sepIra`, `hsa`, `charity`, `harvest`, `roth`, `schCExpense`, `deferIncome`, `extraEst`).

### 3. Run and read
Call `plan_client`. From the result, report:
- The lowest-tax column and its saving versus Base, plus the main trade-off (cash outlay, future-year effect, risk, required elections or documentation).
- Insights the engine flagged: bracket headroom (room before the rate rises — the natural size for a Roth conversion), NIIT threshold proximity, AMT offsets, strategy prerequisites ("Confirm: …"), and engine warnings with their citations.
- Checks: "All N line ties pass" (or which failed), then each flag to confirm.
- Assumptions and open items.

Keep the reply short: the view already shows the numbers. Do not repeat the whole walk in text.

### 4. Iterate
When the user asks for a change ("make the Roth $60k", "add a column with an HSA"), call `plan_client` again with the previous `request` from the last result, edited. The user may also edit in the view's Scenarios tab; the view then updates Claude's context with the new columns.

### 5. Estimated payments (when asked)
Call `calculate_estimated_payments` with prior-year tax and AGI, projected tax from the chosen column, withholding and payments made (only payments the IRS account shows as applied to that year). Report the required payment, both safe harbors, the due dates still ahead and the amount for each. When the projection is uncertain, recommend the prior-year safe harbor. State its limits: no penalty or interest calculation.

### 6. Deliverables
- **Client report:** when the user asks for a report, letter or deliverable (or presses **Client report** in the view), ask in one question for recommendations, client objectives and constraints if not already discussed, then call `build_client_report` with the same source and columns plus `recommendations`, `objectives`, `constraints`, `preparer` and `firm`. Publish the returned `html` as a shareable page (artifact) titled with the returned `title`, or save it as an .html file if artifacts are unavailable; mention it can be printed to PDF. Do not rewrite the report's figures.
- On request, build a workpaper spreadsheet from the result: Summary, 1040 Walk (all 41 rows × columns), Strategies and notes, Insights, Assumptions & open items. Keep source figures from the tool result.
- Cite authority from the strategy `authority` field and engine diagnostics `cite`. Verify any citation or threshold the advice relies on with Bizora's `tax-research` tool (primary authority) and list its numbered sources. If Bizora is unavailable, tell the user to connect Bizora. If it returns a recorded demo answer, say so.

## Additional resources
- `references/input-fields.md` — fact → Tax Master input field map
- `references/scenario-guide.md` — which strategies fit which facts, and what to watch
- `references/ty2025-2026-watchlist.md` — items changed for TY2025–2026 to confirm before advising
