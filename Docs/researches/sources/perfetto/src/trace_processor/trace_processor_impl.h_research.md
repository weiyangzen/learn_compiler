# Research: sources/perfetto/src/trace_processor/trace_processor_impl.h

Source group: `group-007538-cc9150536e7f`
Grouped report: `Docs/researches/groups/group-007538-cc9150536e7f_research.md`

## `sources/perfetto/src/trace_processor/trace_processor_impl.h`
- Purpose: declares `TraceProcessorImpl` as the concrete `TraceProcessor` plus `TraceProcessorStorageImpl` implementation.
- Important symbols: public overrides for parse/query/metrics/metatrace/summarizer APIs; private helpers `RegisterMetricImpl`, `IsRootMetricField`, `CacheBoundsAndBuildTable`, `InitPerfettoSqlConnection`, `IncludeAfterEofPrelude`; nested `InitPerfettoSqlConnectionArgs`.
- State layout: stores immutable `config_`, plugin instances/dataframes, SQL engine, metrics descriptor pool, registered SQL packages, metric maps, interruption flag, EOF/bounds bookkeeping, and summarizer id counter.
- Dependencies: exposes direct coupling to `PerfettoSqlConnection`, plugin APIs, `TraceProcessorContext`, `TraceStorage`, descriptor utilities, and `metrics::SqlMetricFile`.
- Integration role: header makes the implementation’s ownership model explicit, especially that query execution, metric registration, and table restoration all operate against a rebuildable SQL connection over shared storage/context.
- Risks/study notes: comments explain critical invariants: `registered_sql_packages_` is a `list` for stable string storage, `query_interrupted_` must be atomic due to signal-handler use, and cached bounds avoid recomputation over finalized dataframes.
