# Research: sources/perfetto/ui/src/core/cache_manager.ts

Source group: `group-007580-e07337bce4d5`
Grouped report: `Docs/researches/groups/group-007580-e07337bce4d5_research.md`

## `sources/perfetto/ui/src/core/cache_manager.ts`
- Purpose: browser Cache Storage helper for persisting recent trace payloads across reload/discard events.
- Important symbols/config: `TRACE_CACHE_NAME = 'cached_traces'`, `TRACE_CACHE_SIZE = 10`, lazy `Cache` opener, `cacheTrace`, `tryGetTrace`, and `deleteStaleEntries`.
- Dependencies/integration: supports `TraceSource` kinds `ARRAY_BUFFER` and `FILE` only; stores metadata in custom response headers like `x-trace-title`, `x-trace-local-only`, and `expires`.
- Risks/study notes: cache operations silently swallow most errors; expiration is set relative to upload time and also reused as “recency” for pruning oldest entries; very large files can fail cache writes silently and are detected only by a read-back check.
