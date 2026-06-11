# Research: sources/systemtap/testsuite/systemtap.base/process_by_cmd.c

Source group: `group-007667-467508a2a240`
Grouped report: `Docs/researches/groups/group-007667-467508a2a240_research.md`

## `sources/systemtap/testsuite/systemtap.base/process_by_cmd.c`
- Command-name based process fixture with nested calls and two SDT markers.
- Important symbols: `first/second/third`, probes `process_by_cmd:main_start/main_end`, label `l1`.
- Integration role: target for selecting processes by command name rather than PID.
- Study note: call chain gives stack depth between entry and exit markers.
