# Research: sources/perfetto/ui/src/core_plugins/dev.perfetto.MultiTraceOpen/multi_trace_types.ts

Source group: `group-007582-901420a6531f`
Grouped report: `Docs/researches/groups/group-007582-901420a6531f_research.md`

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.MultiTraceOpen/multi_trace_types.ts`
- Purpose: type definitions for trace files across multi-trace modal lifecycle states.
- Important symbols/config: discriminated union `TraceFile` over `not-analyzed`, `analyzing`, `analyzed`, and `error`; base shape is `{uuid, file}`.
- Dependencies/integration/risks: consumed by controller and modal rendering; simple but central for exhaustiveness and state-safe rendering.
