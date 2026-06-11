# Research: sources/perfetto/ui/src/frontend/trace_url_handler.ts

Source group: `group-007584-85d2e422580a`
Grouped report: `Docs/researches/groups/group-007584-85d2e422580a_research.md`

## `sources/perfetto/ui/src/frontend/trace_url_handler.ts`
- Purpose: route-argument dispatcher for permalinks, direct trace URLs, Android Bug Tool, legacy record URLs, and local cache keys.
- Key symbols: `maybeOpenTraceFromRoute()`, `maybeOpenCachedTrace()`, `loadTraceFromUrl()`, `openTraceFromAndroidBugTool()`.
- Dependencies/integration: router, cache manager, `permalink.ts`, ABT loader, legacy frontend `taskTracker`, `AppImpl` trace-opening APIs, modal prompts.
- Risks/study notes: cached-trace logic is explicitly idempotent and history-aware; localhost URL traces are eagerly fetched to a `File` to avoid later share/re-fetch failures; still uses the older task tracker, not the newer public tracker.
