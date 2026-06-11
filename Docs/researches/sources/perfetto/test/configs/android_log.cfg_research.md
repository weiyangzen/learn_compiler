# Research: sources/perfetto/test/configs/android_log.cfg

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/configs/android_log.cfg`
Purpose: long-running Android trace focused on logcat plus scheduler/process context. Important config: two buffers, `android.log` routed to buffer 1 with multiple `log_ids`, `linux.ftrace` and `linux.process_stats` on buffer 0, `write_into_file: true`, `duration_ms: 3600000`. Dependencies: Android log datasource and Linux probe datasources. Integration role: example/test config for mixed userspace/kernel observability. Risk/study note: one-hour duration and file-writing mode assume persistent tracing rather than short CTS-style sessions.
