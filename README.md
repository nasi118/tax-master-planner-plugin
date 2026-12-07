# AI Tax Master Planner

A Claude plugin for individual federal income tax planning (TY2024–2027), running on the
[Tax Master](https://planner.aitaxstrategyadvisors.com/planner/) engine.

**Created by Anastasiya Isayenka, CPA**, founder of [AI Tax Strategy Advisors](https://aitaxstrategyadvisors.com).
Anastasiya is a Big Four–trained tax CPA with about ten years in practice who builds AI tools
that let tax professionals plan faster without giving up the checks a CPA would do by hand.
Website: https://aitaxstrategyadvisors.com · Email: aisayenka@aitaxstrategyadvisors.com

## What it does

| Skill | What it does | Try saying |
|---|---|---|
| **plan-scenarios** | Start from a demo household, or (with a trial link) upload a Form 1040 or describe a household. Base plus up to five planning columns from the 17-strategy library or quick levers, run on the Tax Master engine. Opens the interactive planner view: summary, tax composition, bracket headroom and thresholds, insights, the Form 1040 walk, and an editable scenario builder. Every result shows its checks: each Form 1040 total tied to its parts, the legal authority for each line, and flags for amounts that look missing. Ends with a client-ready report you can share or print. | "Here is last year's return — plan 2026 and give me a client report" |
| **review-workpapers** | Rebuilds the return in Tax Master, reconciles it line by line to the preparer's amounts, lists engine diagnostics, then a reviewer checklist, ranked findings and a sign-off block. | "Review this projection before I send it" |
| **tax-research** | Regulatory questions answered by Bizora Tax Research with numbered primary-authority sources (IRC, regulations, notices, cases, bills). | "Cite the authority for the 2026 SALT phase-down" |
| **train-staff** | Planning and training versions of workpapers, practice cases at three levels on the demo households, walkthroughs, quizzes and planted-error review drills, all graded by the engine. | "Make a Level 2 practice case with an answer key" |

## Free demos and the 30-day trial

- **Free, no account:** the fictional Rivera (TY2025) and Doe (TY2026) demo households, including planning columns built from library strategies, quick levers and growth.
- **Free 30-day trial link:** needed to plan your own clients, import a Form 1040, run the standalone tax and estimated-payment calculators, or enter custom amounts (overrides or adjustments) on a demo. Without one, those requests return a message about the trial. Email aisayenka@aitaxstrategyadvisors.com for a link, then add it in Claude as a custom connector named Tax Master, as the [documentation](https://planner.aitaxstrategyadvisors.com/connector/) describes.
- **Bizora Tax Research** uses your own Bizora account.

## What this plugin connects to and sends

The plugin declares two remote connections in `.mcp.json` and runs nothing on your computer:

| Connection | URL | What Claude sends | Sign-in |
|---|---|---|---|
| Tax Master (AI Tax Strategy Advisors) | `https://planner.aitaxstrategyadvisors.com/api/mcp` | Tax year, filing status and dollar amounts for a household; planning columns; Form 1040 line amounts read from a return you upload; report text you choose to include | None |
| Bizora Tax Research | `https://mcp.api-bizora.ai/mcp` | The tax research questions you ask | Your own Bizora account |

All calculations run on the Tax Master server, which keeps nothing after each request. The skills tell Claude to replace client names with placeholders and never to send Social Security numbers, addresses or account numbers. The plugin contains no scripts, hooks or executables.

Bizora Tax Research is built in as its own connection (each user signs in to Bizora once and uses their own Bizora account): ask a regulatory question ("What does §164(b)(7) say about the 2026 SALT phase-down? Cite authority.") and Claude answers with numbered primary-authority sources. Optional: document storage for client files.

## Privacy Policy

Full policy: https://planner.aitaxstrategyadvisors.com/connector/privacy.html

- **Collection:** only the inputs needed for each calculation (amounts, filing status, planning choices, return line amounts, optional report text).
- **Use:** to compute and return the result. Not sold, not used for advertising or AI training.
- **Storage and retention:** the Tax Master connector is stateless; requests are processed in memory and discarded. The host (Vercel) keeps standard technical request logs, without calculation contents, for a limited period.
- **Third parties:** Vercel (hosting); Bizora, for research questions sent under your own Bizora account and governed by Bizora's privacy policy.
- **Contact:** AI Tax Strategy Advisors, aisayenka@aitaxstrategyadvisors.com

## Support

Website: https://aitaxstrategyadvisors.com · Documentation: https://planner.aitaxstrategyadvisors.com/connector/ · Email: aisayenka@aitaxstrategyadvisors.com

## Limits

Planning estimates only. Federal individual income tax for TY2024 through TY2027; no state
returns or filing. Use fictional or de-identified data unless your deployment is approved
for client data. Review by a qualified preparer is required before advice is given.

## Version
0.7.3 — listing details: display name, documentation, support and repository links; description and README state the free demos and the 30-day trial.

0.7.2 — privacy policy link in the manifest, tax years 2024 through 2027, Bizora-only research, free-tier rules in the skills.

0.7.1 — new name, AI Tax Master Planner; creator credit, website and contact details.

0.7.0 — checks on every result (Form 1040 line ties, authority for each line, flags for amounts to confirm), estimated-payment due dates, branded address planner.aitaxstrategyadvisors.com.

0.6.0 — directory release: privacy policy, documentation, data disclosure.
