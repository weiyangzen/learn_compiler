# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DeeplinkQuerystring/index.ts

Source group: `group-007598-3ce0cd282691`
Grouped report: `Docs/researches/groups/group-007598-3ce0cd282691_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DeeplinkQuerystring/index.ts`
- Purpose: consumes initial route query-string arguments after trace load to select an event, zoom a visual span, and/or open a query tab.
- Important symbols:
  module-global `routeArgsForFirstTrace`;
  plugin dependency on `QueryPagePlugin`;
  `zoomPendingDeeplink`, `selectInitialRouteArgs`.
- Dependencies: route/app types, timeline/time helpers, query-result parser `NUM`, trace selection APIs.
- Integration role: one-shot handoff from app routing into post-load trace UI behavior.
- Risks:
  `table`, `ts`, and `dur` are interpolated directly into SQL from route args; this assumes trusted or sanitized inputs upstream.
  route args are consumed only for the first trace via module-global state.
  selection lookup depends on target tables having `id`, `ts`, and optionally `dur`.
- Study notes: zoom only applies if the requested span is ordered and within trace bounds; query deep link opens a results tab titled `Deeplink Query`.
