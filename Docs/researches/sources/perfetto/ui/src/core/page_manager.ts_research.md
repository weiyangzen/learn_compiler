# Research: sources/perfetto/ui/src/core/page_manager.ts

Source group: `group-007581-c68934eea2d9`
Grouped report: `Docs/researches/groups/group-007581-c68934eea2d9_research.md`

## `sources/perfetto/ui/src/core/page_manager.ts`
- Purpose: page registry and renderer keyed by router page paths, with page retention across navigation.
- Important symbols/config: `registerPage`, `renderPageForCurrentRoute`, `renderPageForRoute`; `previousPages` stores previously visited page/subpage pairs and renders them via `Gate`.
- Dependencies/integration: integrates `Router`, Mithril, `Registry`, and `Analytics`. `TraceImpl`/plugins can register pages through proxies.
- Risks/study notes: inactive pages stay mounted to preserve DOM state, which is good for scroll retention but can retain stale/heavy page state. Analytics logging is deferred with `setTimeout(..., 0)`.
