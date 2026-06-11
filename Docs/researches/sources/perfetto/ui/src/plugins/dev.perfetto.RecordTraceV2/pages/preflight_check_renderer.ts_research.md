# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/pages/preflight_check_renderer.ts

Source group: `group-007601-9c02476f63ee`
Grouped report: `Docs/researches/groups/group-007601-9c02476f63ee_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/pages/preflight_check_renderer.ts`
Purpose: runs async preflight checks and renders progress/results for targets/providers. Important symbols: `PreflightCheckRenderer`, `runPreflightChecks()`, `renderIcon()`, and `renderTable()`. Dependencies/integration: consumes `WithPreflightChecks.runPreflightChecks()`, triggers `m.redraw()`, and is reused by target selection and websocket connection management. Risks/study notes: `results` is never cleared before reruns, so repeated checks append stale rows; `renderIcon()` appears to assign CSS classes inversely (`failed` path appends `ok`, success path appends `error`), which is likely a UI bug.
