# Research: sources/perfetto/ui/src/plugins/org.kernel.Wattson/package_aggregator.ts

Source group: `group-007605-696b8c4abfbb`
Grouped report: `Docs/researches/groups/group-007605-696b8c4abfbb_research.md`

## `sources/perfetto/ui/src/plugins/org.kernel.Wattson/package_aggregator.ts`
- Purpose: shared base plus CPU/GPU-specific package-level Wattson aggregators for area selections.
- Important symbols: abstract `WattsonBasePackageSelectionAggregator`; concrete ids `wattson_plugin_package_aggregation` and `wattson_plugin_gpu_package_aggregation`; `doProbe`, `getQuery`, optional idle-cost column.
- Dependencies: generic aggregation interfaces, `CPU_SLICE_TRACK_KIND`, `RadioGroup`, and Wattson SQL modules such as `wattson.estimates` and `wattson.tasks.attribution`.
- Integration role: CPU variant summarizes precomputed `wattson_plugin_thread_summary`; GPU variant builds its own windowed attribution table and groups by `uid/package_name`.
- Risks: CPU path assumes `wattson_plugin_thread_summary` already exists from thread aggregation and does not recreate prerequisites. GPU path creates and drops shared temporary tables/views, so concurrent consumers could interfere.
