# Research: sources/perfetto/src/traced/probes/metatrace/metatrace_data_source.h

Source group: `group-007550-cc9e68ace9a1`
Grouped report: `Docs/researches/groups/group-007550-cc9e68ace9a1_research.md`

## `sources/perfetto/src/traced/probes/metatrace/metatrace_data_source.h`
Purpose: declares the small metatrace datasource wrapper. State is minimal: task runner, deferred `TraceWriter`, and owned `MetatraceWriter`.

Integration role: standard `ProbesDataSource` implementation used to expose service metatrace through the probes process. Study note: all interesting behavior is delegated to `MetatraceWriter`.
