# Research: sources/perfetto/src/trace_processor/trace_processor_impl.cc

Source group: `group-007538-cc9150536e7f`
Grouped report: `Docs/researches/groups/group-007538-cc9150536e7f_research.md`

## `sources/perfetto/src/trace_processor/trace_processor_impl.cc`
- Purpose: main trace-processor implementation that layers SQL/query/metrics/summarization/plugin behavior on top of `TraceProcessorStorageImpl`.
- Important symbols: constructor plugin bootstrap, `NotifyEndOfFile`, `CacheBoundsAndBuildTable`, `ExecuteQuery`, `RegisterSqlPackage`, `RegisterMetricImpl`, `ExtendMetricsProto`, `ComputeMetric*`, `CreateSummarizer`, `InitPerfettoSqlConnection`, `IncludeAfterEofPrelude`.
- Configuration/build flags: registers many plugins and trace readers unconditionally, with extra branches under `PERFETTO_ENABLE_WINSCOPE`, `PERFETTO_ENABLE_ETM_IMPORTER`, `PERFETTO_TP_INSTRUMENTS`, and gzip support. Metric mount-path skipping is sanitized by `SanitizeMetricMountPaths`.
- Dependencies: depends on nearly the whole TP stack: plugin registry/set, SQL engine, descriptor pools, metrics descriptors, importer modules/readers, heap/deobfuscation trackers, summary code, SQLite interruption, stdlib SQL bundles.
- Integration role: this is the runtime “composition root.” It wires plugins into `TraceReaderRegistry`, contributes dynamic proto importer modules, initializes the SQL engine, loads builtin SQL metrics/stdlib, finalizes plugin dataframes at EOF, and exposes public API operations.
- Risks: constructor is large and order-sensitive. EOF finalization has explicit staging; changing ordering can break parser/sorter/tracker cleanup or dataframe indexing. `RestoreInitialTables` reconstructs the SQL connection and assumes registered object counts are stable. Metric registration logic enforces root-field uniqueness only by name/path maps, so conflicts are surfaced late.
