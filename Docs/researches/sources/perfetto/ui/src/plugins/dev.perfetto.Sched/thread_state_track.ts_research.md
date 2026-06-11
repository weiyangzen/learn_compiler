# Research: sources/perfetto/ui/src/plugins/dev.perfetto.Sched/thread_state_track.ts

Source group: `group-007601-9c02476f63ee`
Grouped report: `Docs/researches/groups/group-007601-9c02476f63ee_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.Sched/thread_state_track.ts`
Purpose: creates the per-thread scheduling-state timeline track. Important symbols: `createThreadStateTrack()`, transformed dataset columns (`state`, `layer`), `COLOR_SCHEME_SLEEPING_IDLE`, and `ThreadStateDetailsPanel`. Dependencies/integration: uses `SliceTrack` over `thread_state`, humanizes state strings in SQL, and pushes sleeping/idle slices into a visually de-emphasized back layer. Risks/study notes: layer assignment is based on raw state codes in SQL while rendering/coloring uses human-readable state strings, so any mapping drift between those representations would be subtle but user-visible.
