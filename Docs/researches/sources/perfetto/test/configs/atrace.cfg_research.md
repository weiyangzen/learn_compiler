# Research: sources/perfetto/test/configs/atrace.cfg

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/configs/atrace.cfg`
Purpose: compact atrace-oriented config layered on `linux.ftrace`. Important config: one ring buffer, many `atrace_categories`, one specific `atrace_apps` target, small kernel buffer/drain settings, `duration_ms: 10000`. Dependencies: atrace support exposed through the ftrace datasource. Integration role: exercises atrace category/app selection rather than raw kernel events. Risk/study note: category availability is device/build dependent.
