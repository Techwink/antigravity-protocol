---
name: ui-qa
description: >-
  Browser-based QA verification workflow using Antigravity's native browser subagent.
  Automatically triggered before presenting diffs whenever changes affect frontend UI,
  client routes, forms, or user-facing web flows.
---

# UI & Browser QA Verification

Run this workflow before presenting final diffs whenever changes affect frontend UI, web routes, client state, or user-facing flows. Use Antigravity's native `browser` subagent (and the project's existing E2E suite if present).

## Steps

1. **Identify Affected Flows:** List the modified pages, components, forms, and happy-path + error-state user journeys.
2. **Run Existing Automated UI/E2E Tests:** Execute the repo's configured UI/Playwright/Cypress tests first if available.
3. **Live Browser Verification:**
   - Start the local dev/preview server if not already running.
   - Delegate visual and interactive verification of the affected flows to the `browser` subagent with clear pass/fail criteria.
   - Inspect for broken layouts, console errors, uncaught exceptions, and failed (`4xx`/`5xx`) network requests.
4. **Clean Up Ephemeral Test Data:** Delete any dummy records, mock uploads, or test accounts created during browser testing (never delete committed repo fixtures).
5. **Report Exact Evidence:** Present observed flows tested, server/console status, and any failures or missing coverage—never claim a flow passed without verifying it after the final edit.
