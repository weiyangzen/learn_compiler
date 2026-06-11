# Research: sources/perfetto/src/traced/probes/ftrace/frozen_ftrace_data_source.cc

Source group: `group-007549-e130f45e1187`
Grouped report: `Docs/researches/groups/group-007549-e130f45e1187_research.md`

## `sources/perfetto/src/traced/probes/ftrace/frozen_ftrace_data_source.cc`
Implements a special data source, `linux.frozen_ftrace`, that drains an already-stopped tracefs instance instead of live tracing. `Start()` validates `instance_name`, opens `Tracefs` under `instances/<name>/`, builds a `ProtoTranslationTable`, creates `CpuReader`s, enables every known event in an `EventFilter`, emits a `START_OF_TRACE` stats packet with `preserve_ftrace_buffer=true`, and posts incremental `ReadTask()` work. `ReadTask()` reads bounded page chunks per CPU until quotas are exhausted, then emits `END_OF_TRACE` stats and parse errors; the destructor clears the tracefs buffer to avoid replay across boots. Dependencies span task scheduling, trace writing, translation tables, `CpuReader`, stats dumping, and generated frozen config/stats protos. Main risks are the strong assumptions called out in comments: same core count as the producing boot, complete event enablement via the translation table, and destructive cleanup in the destructor even if partial parsing/setup occurred.
