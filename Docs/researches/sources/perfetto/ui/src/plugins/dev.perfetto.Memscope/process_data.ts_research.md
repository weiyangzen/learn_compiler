# Research: sources/perfetto/ui/src/plugins/dev.perfetto.Memscope/process_data.ts

Source group: `group-007599-3c58fd4011f4`
Grouped report: `Docs/researches/groups/group-007599-3c58fd4011f4_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.Memscope/process_data.ts`
Purpose: centralize Memscope process-view enums, metric options, OOM buckets, and table row shape. Important symbols are `ProcessGrouping`, `ProcessMetric`, `PROCESS_METRIC_OPTIONS`, `OOM_SCORE_BUCKETS`, and `ProcessMemoryRow`. Dependencies are just CSS color vars in bucket definitions. Integration role: shared model layer for process charts/table/filtering. Risk/study note: metric definitions are based on counter-name strings, so any trace schema rename would break chart/table aggregation silently.
