# Research: sources/perfetto/ui/src/plugins/org.kernel.Wattson/process_aggregator.ts

Source group: `group-007605-696b8c4abfbb`
Grouped report: `Docs/researches/groups/group-007605-696b8c4abfbb_research.md`

## `sources/perfetto/ui/src/plugins/org.kernel.Wattson/process_aggregator.ts`
- Purpose: process-level Wattson aggregation for CPU area selections.
- Important symbols: id `wattson_plugin_process_aggregation`, CPU-track probe using `CPU_SLICE_TRACK_KIND`, and unit-scaling topbar.
- Dependencies: generic aggregation interfaces, `RadioGroup`, and precomputed `wattson_plugin_thread_summary`.
- Integration role: a second-level summarizer over thread aggregation output, grouping by `upid` into process rows with power/energy percentages.
- Risk/study note: like the CPU package aggregator, it assumes thread aggregation has already created prerequisite tables.
