# Research: sources/perfetto/ui/src/plugins/dev.perfetto.QueryLog/index.ts

Source group: `group-007599-3c58fd4011f4`
Grouped report: `Docs/researches/groups/group-007599-3c58fd4011f4_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.QueryLog/index.ts`
Purpose: register a persistent “Query Log” tab plus a command to show it. Important symbols are `QueryLogPlugin`, `ShowQueryLogTab` command id, tab URI `${id}#QueryLogTab`, and the `QueryTab` component. Dependencies: Mithril, Perfetto tab/command APIs, and local styles. Integration role: exposes query-log inspection through the tab system rather than sidebar/page routing. Risk/study note: this file only wires the tab; actual query-log behavior lives in `query_log.ts`, which is not visible here.
