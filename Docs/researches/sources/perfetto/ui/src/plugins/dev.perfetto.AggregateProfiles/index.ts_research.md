# Research: sources/perfetto/ui/src/plugins/dev.perfetto.AggregateProfiles/index.ts

Source group: `group-007588-28bca60b7048`
Grouped report: `Docs/researches/groups/group-007588-28bca60b7048_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.AggregateProfiles/index.ts`
- Purpose: plugin entrypoint that discovers aggregate profiles from trace tables, mounts page state, registers the `/aggregateprofiles` page, and optionally auto-navigates there.
- Important symbols: plugin ID `dev.perfetto.AggregateProfiles`; `store` holds `AggregateProfilesPageState`; `migratePageState` validates persisted state via zod; `getProfiles` enumerates scopes from `__intrinsic_aggregate_profile`; `getProfileMetrics` builds `QueryFlamegraphMetric` descriptors.
- Dependencies/integration: uses Perfetto plugin/page APIs, zod schema from `types.ts`, engine query helpers `NUM`/`STR`, and `Flamegraph` metric conventions. Depends on trace tables `__intrinsic_aggregate_profile` and `__intrinsic_aggregate_sample`, plus SQL module `callstacks.stack_profile`.
- Behavior: only registers the page/sidebar item if at least one profile has metrics; on `trace.onTraceReady`, navigates to the page if the trace has no tracks.
- Risks: SQL interpolates `scope` directly into the query string without escaping; navigation heuristic is intentionally acknowledged as suboptimal in the TODO; profile discovery serially awaits `getProfileMetrics` per scope.
- Study notes: the per-profile flamegraph metric query aggregates sample values by `callsite_id`, then expands them through `_callstacks_for_stack_profile_samples!`.
