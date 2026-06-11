# Research: sources/perfetto/src/traced/probes/probes_producer.cc

Source group: `group-007551-20b46b6eb29b`
Grouped report: `Docs/researches/groups/group-007551-20b46b6eb29b_research.md`

## `sources/perfetto/src/traced/probes/probes_producer.cc`
Central producer orchestration for traced probes: manages IPC connection/reconnect, registers all data-source descriptors, creates per-instance probe objects, tracks sessions, mediates flush/stop/clear-incremental-state, and bridges ftrace metadata to other probes. Important symbols: `CreateDSInstance<T>` specializations, `kAllDataSources`, connection backoff constants, `pending_flushes_`, `session_data_sources_`, watchdog crash keys, and `FlushForWatchdogAndCrash`; Android, Linux, statsd, ftrace, process, inode, and system probes are all registered here. Risks/study notes: descriptor uniqueness check compares descriptor pointers rather than names, flush logic must tolerate synchronous callbacks, restart reconstructs the object in place, and cross-data-source integration (`OnFtraceDataWrittenIntoDataSourceBuffers`) is a key coupling point.
