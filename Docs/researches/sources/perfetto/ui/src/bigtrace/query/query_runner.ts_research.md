# Research: sources/perfetto/ui/src/bigtrace/query/query_runner.ts

Source group: `group-007575-ea1e9bd5ffa9`
Grouped report: `Docs/researches/groups/group-007575-ea1e9bd5ffa9_research.md`

## `sources/perfetto/ui/src/bigtrace/query/query_runner.ts`
Main execution/cancel/resume coordinator for query tabs. It owns a `PollingController`, creates `BigtraceQueryClient`s from `endpointStorage`, loads filters from `bigTraceSettingsStorage`, forwards lifecycle aborts with `forwardAbort()`, and routes to `runAsync()` or `runSync()` depending on `tab.materialize`. Integration role is central; risks include many side-effectful mutations on shared tab state, mixed wall-clock/performance timing sources, and sync/async result semantics diverging in subtle ways.
