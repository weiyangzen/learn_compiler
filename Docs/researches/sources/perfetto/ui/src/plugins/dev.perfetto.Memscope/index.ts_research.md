# Research: sources/perfetto/ui/src/plugins/dev.perfetto.Memscope/index.ts

Source group: `group-007599-3c58fd4011f4`
Grouped report: `Docs/researches/groups/group-007599-3c58fd4011f4_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.Memscope/index.ts`
Purpose: plugin entrypoint that adds a “Memscope” sidebar page and owns the top-level live-session lifecycle. Important symbols are plugin `id`/`description`, the `session` closure variable inside `onActivate`, and route `/memscope`. Dependencies: `RecordPageV2` plugin, `ConnectionPage`, `Dashboard`, and `LiveSession`. Integration role: route toggles between connection UI and active dashboard, disposing the session on stop and forcing redraws on snapshots. Risk/study note: session state lives in a function-local variable, so navigation/re-activation behavior depends on Perfetto page lifecycle rather than persisted plugin state.
