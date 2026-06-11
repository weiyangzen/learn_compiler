# Research: sources/perfetto/test/configs/scheduling.cfg

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/configs/scheduling.cfg`
Purpose: simple scheduler trace preset. Important config: one discard buffer shared by `linux.ftrace` and `linux.process_stats`, core scheduling/process lifecycle events, 10-second duration. Dependencies: standard Linux probes. Integration role: minimal, readable scheduling example. Study note: comments make this a good onboarding config for event-to-process-resolution relationships.
