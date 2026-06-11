# Research: sources/perfetto/ui/src/core/load_trace.ts

Source group: `group-007581-c68934eea2d9`
Grouped report: `Docs/researches/groups/group-007581-c68934eea2d9_research.md`

## `sources/perfetto/ui/src/core/load_trace.ts`
- Purpose: top-level trace loading pipeline. It creates the engine, streams/parses trace data, restores state, runs plugins, sets viewport/minimap, caches the trace, navigates to the initial route, and finally executes startup commands.
- Important symbols/config: `loadTrace`, `createEngine`, `loadTraceIntoEngine`, `getTraceInfo`, `computeVisibleTime`; multiple feature flags feed TraceProcessor config (`cropTrackEvents`, `ingestFtraceInRawTable`, `forceFullSort`, Chrome reliable-range flags). `defineMaxLayoutDepthSqlFunction()` injects a SQL helper into the engine.
- Dependencies/integration: bridges `AppImpl`, `Engine`/`EngineBase`, `HttpRpcEngine` vs `WasmEngineProxy`, `TraceStream` implementations, plugin lifecycle, state serialization, router, cache manager, omnibox status, and modal UI. `TraceImpl` is constructed only after trace metadata is queried.
- Risks/study notes: startup command ordering is explicitly critical: URL commands before settings commands. HTTP RPC mode has a special “already loaded” path (`restoreInitialTables`). `computeVisibleTime()` comment says “move start to first ftrace event” but uses `Time.min(ftraceBounds.start, visibleEnd)`, which only guarantees not passing the end; worth verifying intended behavior. Multi-trace cache UUID generation is a temporary client-side workaround via `sha1(sortedUuids.join(';'))`.
