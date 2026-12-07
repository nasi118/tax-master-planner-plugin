---
name: tax-research
description: >
  This skill should be used when the user asks a federal tax regulatory or authority
  question: "what does section X say", "cite the authority for", "what is the 2026 limit for",
  "is this still in effect after the 2025 law", "find the regulation / notice / case on",
  "check this citation", "check the authority for this Tax Master flag", or wants primary-authority references for a memo, workpaper or
  planning position. Answers through Bizora Tax Research.
metadata:
  version: "0.4.0"
---

# Tax Research (Bizora)

Answer federal tax research questions with primary authority, using Bizora Tax Research (IRC, Treasury Regulations, IRS notices, revenue rulings and procedures, publications, Tax Court cases, enacted bills).

**Which tool:** use Bizora's `tax-research` tool from the plugin's Bizora connection. The first time, Claude asks the user to sign in to Bizora; research then runs on the user's own Bizora account and credits. If that connection is unavailable, use the Tax Master connector's `research_tax_question` if it is listed; otherwise tell the user to connect Bizora.

## Workflow

1. **Frame one precise question per call.** Include the tax year, filing status or entity type when relevant, and ask for primary authority. Split a multi-part question into separate calls. Remove client names and identifying details.
2. **Call Bizora's `tax-research`** (query = the question). Present the answer in plain language first, then the key rule, then the sources. Bizora marks citations with long IDs in brackets; replace each with a number [1], [2]… and list the matching source documents (file name and link from `sources`) under **Sources**. Drop retrieved sources the answer never cites.
3. **Label what came back.**
   - If the result says it is a *recorded demo answer*, say so in one line and note that it may not match the exact question.
   - If research is not connected, say so and answer from general knowledge only with a clear "not verified against primary authority" label.
4. **Separate authority from inference.** State what the cited text says, then any conclusion you draw from it, marked as such. Flag where the answer depends on facts or on inflation-adjusted amounts not yet published.
5. **Planner flags.** When the request comes from the planner view's **Check authority** button, confirm or correct the flag's rule and any dollar threshold it uses, cite the sources, and say plainly if Bizora's answer disagrees with the flag.
6. **Connect to the plan when useful.** If the question bears on a client projection, offer to model it with `plan_client` (for example a column testing the threshold).

## Citation format
IRC §199A(b)(2) · Treas. Reg. §1.199A-1(b) · Rev. Proc. 2025-32 · Notice 2026-5 · IRS Publication 590-A · *Case Name*, 142 T.C. 348 (2014) · Pub. L. 119-21, §70105.

## Limits
Research answers inform planning; they are not legal advice. Hierarchy of weight: statute, regulations, courts, revenue rulings and procedures, then publications. Do not state that a case is still good law; note the decision date.
