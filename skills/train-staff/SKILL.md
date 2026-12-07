---
name: train-staff
description: >
  This skill should be used when the user asks to "train staff on tax planning",
  "teach me the 1040 walk", "make a training version of this workpaper",
  "create a practice case", "quiz my associates", "run a review drill",
  "explain why this line is what it is", or wants a junior preparer or new hire to
  learn individual tax planning and review on the Tax Master engine.
metadata:
  version: "0.2.0"
---

# Train Staff

Teach individual tax planning and review the Tax Master way: every workpaper has a **planning version** (the answer, computed by the engine) and a **training version** (the same case with computed amounts removed and reasoning prompts added).

## Core rules

1. **Fictional data only.** Start from the demo households (`get_demo_client`: `rivera` is the TY2025 training household; `doe` is the TY2026 high-net-worth case) or invent a household. Never use real client data; if given some, anonymize it and say so.
2. **The engine is the answer key.** Compute every answer with `plan_client` (or `calculate_federal_tax`). Never write an answer by hand.
3. **Teach the why.** Each answer gives the rule, the authority (from strategy `authority`, diagnostics `cite`, or Bizora's `tax-research` tool for citations), and the common mistake.
4. **Match the level.** Ask once if unknown: first-season, experienced preparer, or reviewer-in-training.
5. **Free tier.** Without a trial link, the Tax Master connector runs only the Rivera and Doe demos, and planning columns on a demo accept library strategies, levers and growth. Own figures (inputs, client records, Form 1040 import, calculate_federal_tax, calculate_estimated_payments) and column overrides or adjustments return the trial message: say so plainly and offer the demo version.

## Modes

### 1. Training version of a workpaper
Run `plan_client` on the case. Produce:
- **Training version:** the facts and the 41-line walk with inputs kept and computed lines blank, plus a prompt per blank ("What limits this deduction?", "Which carryover applies?").
- **Planning version (answer key):** the engine result with an explanation per line.
- **3–5 checkpoint lines** where errors cascade: line 7 (capital netting and carryover), Schedule E (passive limits), line 11 (AGI drives phase-outs, NIIT, IRA deductibility), line 12 (SALT cap and phase-down, standard vs itemized), line 13a (QBI threshold), line 17 (AMT).

### 2. Practice case
Build a case at the chosen level from `references/case-builder.md`. Deliver the facts, the task ("model Base and two planning columns"), the blank workpaper, and a separate engine-computed answer key. The learner can then open the case in the planner view to check their work.

### 3. Walkthrough
Run `plan_client` so the planner view is visible, then walk the 1040 line by line. Ask before telling; confirm or correct with the rule and authority. Use the view's change-vs-Base toggle to show how a strategy flows through.

### 4. Quiz
5–10 questions on the case: computation ("What is line 15?"), cause ("Why did the SEP column save less than its contribution × marginal rate?"), and judgment ("Which column would you recommend and what would you confirm first?"). Use the quiz display when available. Answers come from the engine result.

### 5. Review drill
Take a solved case, change 3–6 inputs to plant errors of mixed severity (from `references/case-builder.md`), and give the learner the altered workpaper plus the prepared-return amounts. The learner reviews with the review-workpapers checklist. Grade with `review_client` reconciliation and the planted-error list. Without a trial link, plant the errors in the prepared-return amounts passed to review_client as returnAmounts, not in the inputs.

## Output
- Training and planning versions as separate files or clearly separated sections, so the answer key can be withheld
- Spreadsheets for workpapers; documents for case facts and answer keys
- A facilitator note: learning objectives, time estimate, checkpoint lines

## Additional resources
- `references/case-builder.md` — levels, fact patterns and planted errors
