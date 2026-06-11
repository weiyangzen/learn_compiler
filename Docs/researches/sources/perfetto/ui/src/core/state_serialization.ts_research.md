# Research: sources/perfetto/ui/src/core/state_serialization.ts

Source group: `group-007581-c68934eea2d9`
Grouped report: `Docs/researches/groups/group-007581-c68934eea2d9_research.md`

## `sources/perfetto/ui/src/core/state_serialization.ts`
- Purpose: serialize/deserialize trace UI state excluding the outer trace-source permalink wrapper.
- Important symbols/config: `serializeAppState`, `parseAppState`, `deserializeAppStatePhase1`, `deserializeAppStatePhase2`, `JsonSerialize`.
- Dependencies/integration: depends on `TraceImpl`, zod schema/types from `state_serialization_schema.ts`, result helpers, and `HighPrecisionTimeSpan`. `load_trace.ts` runs phase 1 before plugins and phase 2 after plugins.
- Risks/study notes: selection serialization stores only one current selection. Phase split is important: plugin store state is restored before plugin loading; viewport/pins/notes/selection are restored after plugins and tracks exist. `JsonSerialize` is required for bigint-safe JSON encoding.
