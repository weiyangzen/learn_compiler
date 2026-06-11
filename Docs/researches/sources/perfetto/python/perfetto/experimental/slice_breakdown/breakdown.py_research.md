# Research: sources/perfetto/python/perfetto/experimental/slice_breakdown/breakdown.py

Source group: `group-007480-8eeea59c7773`
Grouped report: `Docs/researches/groups/group-007480-8eeea59c7773_research.md`

## `sources/perfetto/python/perfetto/experimental/slice_breakdown/breakdown.py`
- Provides higher-level trace analysis helpers that build SQL views/tables inside a `TraceProcessor` session and return pandas dataframes summarizing userspace slice self-time.
- `compute_breakdown(...)` derives bounds, creates helper view `modded_names`, flattens slices with `experimental_flat_slice`, joins thread state via `SPAN_JOIN`, optionally filters by `process.name` glob and `thread.is_main_thread`, then aggregates duration statistics and counts by process/thread/state/stack.
- `compute_breakdown_for_startup(...)` scopes the analysis to a single startup window by querying `android.startup.startups`; it raises `TraceProcessorException` when zero or multiple matching startups exist.
- Risks/study notes: SQL is built with f-strings, so filter values are interpolated directly; the function mutates TP session state (`DROP VIEW/TABLE`, `CREATE VIEW/VIRTUAL TABLE`); pandas is required because both helpers call `as_pandas_dataframe()`.
