# Research: sources/perfetto/ui/src/frontend/views/engine_status_badge.ts

Source group: `group-007584-85d2e422580a`
Grouped report: `Docs/researches/groups/group-007584-85d2e422580a_research.md`

## `sources/perfetto/ui/src/frontend/views/engine_status_badge.ts`
- Purpose: sidebar footer badge summarizing engine mode and pending-query/failure state.
- Key symbols: `EngineStatusBadge`, `resolveMode()`.
- Dependencies/integration: reads current trace engine plus `app.httpRpc` fallback state; uses sidebar badge CSS classes.
- Risks/study notes: label `"WSM"` looks like a typo for `"WASM"`; pre-engine mode inference is intentionally approximate until actual engine creation.
