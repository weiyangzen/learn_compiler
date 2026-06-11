# Research: sources/perfetto/test/configs/statsd.cfg

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/configs/statsd.cfg`
Purpose: Android statsd tracing config. Important config: one ring buffer, datasource `android.statsd`, one push atom and one periodic pull atom config, 10-second duration. Dependencies: Android statsd producer and atom availability. Integration role: fixture for statsd-backed tracing. Risk/study note: atom IDs/package permissions are Android-version dependent.
