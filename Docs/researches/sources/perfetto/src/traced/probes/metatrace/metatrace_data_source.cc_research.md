# Research: sources/perfetto/src/traced/probes/metatrace/metatrace_data_source.cc

Source group: `group-007550-cc9e68ace9a1`
Grouped report: `Docs/researches/groups/group-007550-cc9e68ace9a1_research.md`

## `sources/perfetto/src/traced/probes/metatrace/metatrace_data_source.cc`
Purpose: wraps `MetatraceWriter` as a probe datasource so tracing sessions can capture Perfetto’s own metatrace events. `Start` allocates/enables the writer with `metatrace::TAG_ANY`; `Flush` delegates to `WriteAllAndFlushTraceWriter`.

Important symbols/configuration: descriptor name comes from `MetatraceWriter::kDataSourceName`; destructor disables metatracing. Integration role: bridge between probe lifecycle and tracing-service metatrace infrastructure. Risk/study note: destructor assumes `metatrace_writer_` was initialized before disable is called.
