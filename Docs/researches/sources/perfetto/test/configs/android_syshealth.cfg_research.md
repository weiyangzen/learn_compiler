# Research: sources/perfetto/test/configs/android_syshealth.cfg

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/configs/android_syshealth.cfg`
Purpose: large “system health” Android config for broad performance diagnosis. Important config: five ring buffers with dedicated roles, `track_event`, `linux.process_stats`, `linux.sys_stats`, `linux.system_info`, `frametimeline`, `android.power`, `android.log`, packages/system properties, extensive `linux.ftrace` + atrace categories/apps, `android.statsd`, wakelocks, periodic file flushing, `incremental_state_config`. Dependencies: many Android-only producers plus ftrace and statsd support. Integration role: near-production preset for rich device profiling. Risks/study notes: high overhead potential, large file/buffer sizes, Android-only data sources, and symbolization/atrace requirements make it environment-sensitive.
