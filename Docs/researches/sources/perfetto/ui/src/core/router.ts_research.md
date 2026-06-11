# Research: sources/perfetto/ui/src/core/router.ts

Source group: `group-007581-c68934eea2d9`
Grouped report: `Docs/researches/groups/group-007581-c68934eea2d9_research.md`

## `sources/perfetto/ui/src/core/router.ts`
- Purpose: parses and normalizes client-side `#!` routes plus route args, and propagates `local_cache_key` across navigations.
- Important symbols/config: `ROUTE_PREFIX`, `Route`, `Router.navigate`, `parseFragment`, `parseUrl`, `crashIfLivelock`.
- Dependencies/integration: uses Mithril query parsing/building and `ROUTE_SCHEMA` validation. `load_trace.ts` navigates through this router after trace load.
- Risks/study notes: `onhashchange` may rewrite history entries to normalize args/fragments or propagate `local_cache_key`; livelock detection trips if >20 rewrites in 1s. Search-string args are merged with fragment args, with fragment taking precedence.
