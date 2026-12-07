---
name: review-workpapers
description: >
  This skill should be used when the user asks to "review this projection",
  "review the workpapers", "check this 1040", "tie out the return",
  "reconcile to the software", "is this plan ready to send", "do a reviewer pass",
  "compliance check", or hands over a tax projection, draft Form 1040, or planning
  workpaper and wants errors, risks and open items found before it goes to a client.
metadata:
  version: "0.3.0"
---

# Review Workpapers

Act as the reviewer on an individual income tax projection or draft return, using the Tax Master engine as the independent recomputation (`review_client`, `plan_client`). Report findings; do not silently rework the preparer's file.

## Core rules

1. **Recompute with the engine, not by hand.** Rebuild the return in Tax Master and compare. A figure that cannot be reproduced from the stated inputs is a finding. If the Tax Master tools are unavailable, say so and ask before falling back to a manual recomputation in code labeled "unverified".
2. **Engine agreement is not tax-law validation.** A match proves consistency with Tax Master; positions and thresholds the advice relies on still need authority (verify each with Bizora's `tax-research` tool, which returns primary-authority citations; if Bizora is unavailable, tell the user to connect Bizora).
3. **Rank by consequence** to the client, not by effort to fix.
4. **Data.** Fictional or de-identified data unless the deployment is approved for client data.
5. **Free tier.** Without a trial link, the Tax Master connector runs only the Rivera and Doe demos, and planning columns on a demo accept library strategies, levers and growth. Own figures (inputs, client records, Form 1040 import, calculate_federal_tax, calculate_estimated_payments) and column overrides or adjustments return the trial message: say so plainly and offer the demo version.

## Workflow

1. **Scope.** Identify the item (projection, draft return, scenario workpaper), tax year, filing status, version and preparer. Read every attached file, or pull it from ~~document storage.
2. **Rebuild.** Map the preparer's inputs to Tax Master fields (see the plan-scenarios skill's `input-fields.md`) and the scenarios to planning columns. Use a full `client` record when the file has module detail (passive activities, capital lots, K-1s).
3. **Reconcile.** Call `review_client` with `returnAmounts` keyed by walk line (`l1a`, `l9`, `l11`, `l12`, `l13a`, `l15`, `l16`, `l17`, `l24`, `l33`, `l34`, `l37` …) from the preparer's file and a `tolerance` (default $1). Every `difference` is a finding; trace the cause.
4. **Engine checks.** From `review_client`: report `checks` first (every Form 1040 line tie must pass; a failed tie stops the review), then each flag in `checks.flags` as a finding with its cite, then engine and module diagnostics (with citations), scenario diagnostics, source coverage gaps, and pending supporting documents.
5. **Source conflicts.** When the file holds more than one version of a document (original and corrected 1099, preliminary and revised K-1, draft and final organizer), use the latest and list the superseded version as a finding. Verify estimated payments against the IRS account, not the client's tracker.
6. **Checklist.** Work through `references/review-checklist.md` for judgment items the engine cannot see (elections, documentation, eligibility, presentation). Skip sections that do not apply in one line.
7. **Cascade.** For each error, run `plan_client` with the corrected input as a planning column ("Corrected: …") to show the full downstream effect on AGI-based limits, NIIT, QBI, credits and carryforwards in one finding.

## Output

Lead with a one-paragraph verdict: **Ready**, **Ready with minor changes**, or **Not ready**, and why.

Then a findings table:

| # | Severity | Line / area | Finding | Impact ($ / risk) | Proposed fix | Authority |
|---|---|---|---|---|---|---|

Severity: **Critical** (wrong tax, missed election or deadline, penalty exposure) · **Significant** (material misstatement of a scenario or carryforward, unsupported position) · **Minor** (presentation or documentation, no tax effect) · **Question** (needs client or preparer input).

Then the reconciliation summary (matched / differences / pending), **Open items** for the client, and a **sign-off block**: Reviewer, Date, Version reviewed, Status. Offer the findings as a spreadsheet when the list is long.

## Additional resources
- `references/review-checklist.md` — judgment review points beyond the engine
