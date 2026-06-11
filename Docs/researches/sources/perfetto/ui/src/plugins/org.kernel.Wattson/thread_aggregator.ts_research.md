# Research: sources/perfetto/ui/src/plugins/org.kernel.Wattson/thread_aggregator.ts

Source group: `group-007605-696b8c4abfbb`
Grouped report: `Docs/researches/groups/group-007605-696b8c4abfbb_research.md`

## `sources/perfetto/ui/src/plugins/org.kernel.Wattson/thread_aggregator.ts`
- Purpose: thread-level Wattson aggregation for CPU selections or Wattson per-thread tracks, with an action to materialize per-thread power tracks.
- Important symbols: id `wattson_plugin_thread_aggregation`, selected CPU/UTID probe logic, `addWattsonThreadTrack`, and generated prerequisite tables like `_wattson_ui_windowed_tasks` and `wattson_plugin_thread_summary`.
- Dependencies: generic aggregation interfaces, `CPU_SLICE_TRACK_KIND`, `WATTSON_THREAD_TRACK_KIND`, `Button`, `RadioGroup`, and trace-processor modules `wattson.aggregation`.
- Integration role: foundational aggregator that other CPU Wattson aggregators depend on, because it materializes thread summary tables reused later.
- Risks: SQL `WHERE` is built from selected CPU/UTID lists; empty selections are handled, but shared temporary object names mean repeated runs overwrite prior state by design.
