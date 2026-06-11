# Research: sources/perfetto/ui/src/core/trace_info_impl.ts

Source group: `group-007581-c68934eea2d9`
Grouped report: `Docs/researches/groups/group-007581-c68934eea2d9_research.md`

## `sources/perfetto/ui/src/core/trace_info_impl.ts`
- Purpose: extends public `TraceInfo` with the internal `TraceSource`.
- Important symbols/config: `TraceInfoImpl` interface only.
- Dependencies/integration: used by `TraceImpl` and load/caching logic that need both public metadata and source details.
- Risks/study notes: no logic here; this is an internal typing bridge.
