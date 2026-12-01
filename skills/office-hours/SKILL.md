---
name: office-hours
description: >-
  Pre-PRD product and scope interrogation workflow. Automatically triggered before
  drafting a PRD for new features, enhancements, or major structural changes to
  validate user pain, narrow the MVP wedge, check existing reuse, and lock non-goals.
---

# Office Hours (Pre-PRD Discovery)

Run this workflow **before** writing a PRD whenever starting a new feature, enhancement, or multi-file structural change. Do not write code or modify files during this stage.

## Steps

1. **Inspect Context First:** Briefly check existing codebase structure, related modules, and open-source/low-maintenance options before questioning the user.
2. **Ask 3–5 Sharp Forcing Questions:** Avoid generic filler. Focus on:
   - **Concrete Pain & Evidence:** What exact problem or bottleneck are we solving, and what evidence shows it happens now?
   - **Narrowest Wedge (MVP):** What is the smallest usable slice that delivers value without overbuilding?
   - **Reuse vs. Build:** Can existing project modules or low-maintenance open-source tools solve part of this instead of custom code?
   - **Non-Goals & Boundaries:** What are we explicitly *not* building in this iteration?
   - **3rd-Party Ban & Compliance Risks:** Does this touch external messaging, email, telephony, scraping, or rate-limited APIs where bounce rates, call rates, consent/DND, or ToS violations could ban accounts?
   - **Success & Verification:** How will we prove it works (unit, integration, security, and UI criteria)?
3. **Align & Lock Scope:** Summarize the agreed answers concisely, resolve any open trade-offs, and identify the target SemVer bump (`MINOR` vs. `MAJOR`).
4. **Handoff to PRD:** Only after alignment, draft the PRD (always with `RequestFeedback: false`) and wait for explicit user approval (`implement`) before modifying code.
