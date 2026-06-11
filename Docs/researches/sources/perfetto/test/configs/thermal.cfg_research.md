# Research: sources/perfetto/test/configs/thermal.cfg

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/configs/thermal.cfg`
Purpose: thermal tracing preset. Important config: two discard buffers, `linux.ftrace` with thermal tracepoints and modest kernel buffer/drain settings, 10-second duration. Dependencies: thermal tracepoints in kernel. Integration role: narrow hardware-health tracing config. Risk/study note: missing `target_buffer` means default buffer routing is relied on.
