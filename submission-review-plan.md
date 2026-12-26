# Submission review queue — plan

Status: DECISIONS LOCKED (2026-12-26) — defaults approved: manual-copy promotion with status column, on-request AI pre-screening, tab name pending_submissions. Sheet side built; Apps Script retarget is Martin's step (see Pending tasks).

## Pending tasks (Martin-only)

1. Open the Apps Script project behind the submit webhook.
2. In `doPost`, change the target sheet name from `resources_submissions` to `pending_submissions` (one string; e.g. `getSheetByName("pending_submissions")`).
3. Deploy → Manage deployments → Edit (pencil) → Version: New → Deploy. Same `/exec` URL, so `submit.html` is untouched.
4. Test: submit a dummy resource via the live form, confirm the row lands in `pending_submissions` and NOT in `resources_submissions`. Do not publish the pending tab.

Curation loop: review `pending_submissions` → copy approved rows' 8 data columns into `resources_submissions` → set status/reviewed_at (or delete the queue row) → sync cron goes live within ~30 min, or run the workflow manually for immediate. Ask Hermes to "check the queue" for an AI-rubric pre-screen.

## Goal

The submit form currently appends straight to the published `resources_submissions`
tab, so every submission goes live within ~30 minutes. Change it to a
pnpfinder-style two-stage flow: form → private review queue → Martin curates →
approved rows added to the prod tab → sync picks them up.

## Current pipeline (traced)

1. `submit.html` POSTs JSON to a Google Apps Script `/exec` webhook (URL hardcoded
   in `submit.html` line 88).
2. The Apps Script `doPost` appends the row to the `resources_submissions` tab
   (confirmed by Martin: submissions land directly in the tab that goes to prod;
   the tab carries the `submitted_at`/`source` columns the webhook sends).
3. `resources_submissions` is the tab published as CSV (repo variable
   `GOOGLE_SHEETS_RESOURCES_CSV_URL`).
4. `.github/workflows/sync-resources-from-sheets.yml` downloads that CSV every
   30 min, normalizes to `data/resources.csv`, commits on change → GitHub Pages.

## Target pipeline

1. Form POST unchanged → Apps Script (same `/exec` URL).
2. Apps Script appends to a NEW private tab `pending_submissions` instead.
3. Martin reviews the queue, marks/approves rows, and copies approved rows into
   `resources_submissions` (the published prod tab).
4. Sync workflow unchanged — picks up the prod tab as today.

Nothing changes in the GitHub workflow, the frontend, or `server.js`.

## Changes required

### Sheet (I can do via connector, or Martin manually)

- New tab `pending_submissions`, NOT published, columns:
  `submitted_at, source, category, title, description, link, image, tags, status, reviewed_at, notes`
  - `status`: pending / approved / rejected (free text or dropdown)
  - `reviewed_at`, `notes`: optional curation record
- `resources_submissions` tab: unchanged (stays published, stays the sync source).

### Apps Script (Martin-only — his Google account)

In the Apps Script project behind the webhook, change the target sheet in
`doPost` from `resources_submissions` to `pending_submissions` (one string
change, e.g. `SpreadsheetApp.getActiveSpreadsheet().getSheetByName("pending_submissions")`
— exact edit depends on his current code). Then redeploy via
Deploy → Manage deployments → Edit → Version: New → Deploy. Editing the
existing deployment keeps the same `/exec` URL, so `submit.html` needs no change.

### Frontend / workflow

- No changes. `submit.js` duplicate-check still compares against the live
  `data/resources.csv` (see limitations).

## Curation workflow (day-to-day)

1. New submission lands in `pending_submissions` with status blank/pending.
2. Martin opens the tab, reviews (optionally asks Hermes to pre-screen against
   the AI-review rubric — see open decisions).
3. Approved: copy the row's 8 data columns into `resources_submissions`, set
   status=approved + reviewed_at in the queue tab (or delete the queue row).
   Rejected: set status=rejected + reason in notes (or delete).
4. Sync cron publishes approved additions within ~30 min; or run the workflow
   manually (`workflow_dispatch`) for immediate go-live.

## Limitations / notes

- The form's duplicate check only sees what's already live. Two identical
  submissions in the queue both land; curation catches the dup. Acceptable.
- The new tab must never be published as CSV (it would bypass review).
- `ai_resources_removed` tab (created today) is unaffected.
- Existing prod rows stay where they are; nothing migrates.

## Open decisions (see chat)

1. Promotion flow: status column + manual copy vs plain copy vs auto-promote.
2. Whether Hermes pre-screens the queue against the AI rubric on request.
3. Tab name (default: `pending_submissions`).
