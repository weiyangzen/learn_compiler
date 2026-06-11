# Research: sources/perfetto/test/configs/background.cfg

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/configs/background.cfg`
Purpose: trigger-based background trace template. Important config: two ring buffers, ftrace on buffer 0, android log on buffer 1, `trigger_config` with one named trigger, `STOP_TRACING`, and long `trigger_timeout_ms`. Dependencies: trigger handling plus Android log/ftrace producers. Integration role: example of “arm trace now, stop later on trigger.” Risk/study note: no `duration_ms`; lifetime is governed by trigger logic and timeout.
