# Research: sources/perfetto/ui/src/core/trace_source.ts

Source group: `group-007581-c68934eea2d9`
Grouped report: `Docs/researches/groups/group-007581-c68934eea2d9_research.md`

## `sources/perfetto/ui/src/core/trace_source.ts`
- Purpose: discriminated union defining all supported trace input sources plus optional serialized app state.
- Important symbols/config: `TraceSource` union with `FILE`, `MULTIPLE_FILES`, `URL`, `STREAM`, `HTTP_RPC`, `ARRAY_BUFFER`; array-buffer-specific `uuid`, `localOnly`, `pluginArgs`.
- Dependencies/integration: consumed heavily by `load_trace.ts`, caching, plugin opener args, and download/share logic.
- Risks/study notes: only `ARRAY_BUFFER` carries plugin opener args and cache UUID hints. `serializedAppState` sits in shared `CommonTraceProps`, enabling state restoration regardless of source type.
