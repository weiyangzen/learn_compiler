# Research: sources/perfetto/infra/ci/frontend/static/script.js

Source group: `group-007467-fd3bb2573b28`
Grouped report: `Docs/researches/groups/group-007467-fd3bb2573b28_research.md`

## `sources/perfetto/infra/ci/frontend/static/script.js`
Purpose: client-side Mithril app for CI status, runners, workflows, and patchset/job views.

- Global state tracks PRs, checks, patchsets, main-branch commits, runners, workflow runs, row expansion state, and redraw throttling.
- Routes:
  - `/cls` and `/cls/:cl` render CL/pre-submit + post-submit tables.
  - `/jobs` and `/jobs/:jobId` render runner/workflow tables.
- `JOB_TYPES` encodes expected job columns and drives table structure.
- Fetch layer hits backend endpoints `/gh/*`, normalizes GitHub check names with regex, and maps statuses to Material icons.
- `scheduleRedraw` batches view updates via `requestAnimationFrame`.
- Integration role: browser UI over the Flask API defined in `main.py`.
- Risks/study notes: comments still mention Gerrit in places although the implementation is GitHub-based; many fetches lack robust error handling; `term`, `fitAddon`, and `searchAddon` are declared but unused in the visible code.
