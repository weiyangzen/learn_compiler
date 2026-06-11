# Research: sources/perfetto/ui/src/public/app.ts

Source group: `group-007605-696b8c4abfbb`
Grouped report: `Docs/researches/groups/group-007605-696b8c4abfbb_research.md`

## `sources/perfetto/ui/src/public/app.ts`
- Purpose: pre-trace and app-wide public API surface available to plugins.
- Important symbols: `App` interface, manager properties (`commands`, `sidebar`, `omnibox`, `plugins`, `settings`, etc.), current `trace?`, navigation/open/close methods, `isInternalUser`.
- Integration role: root host interface; `Trace` later extends this with trace-scoped capabilities.
- Risk/study note: large surface area means interface churn affects many plugins.
