# Research: sources/perfetto/src/traced/probes/ftrace/tracefs_unittest.cc

Source group: `group-007550-cc9e68ace9a1`
Grouped report: `Docs/researches/groups/group-007550-cc9e68ace9a1_research.md`

## `sources/perfetto/src/traced/probes/ftrace/tracefs_unittest.cc`
Purpose: unit-tests pure logic inside `Tracefs`, especially clock parsing, per-CPU buffer page rounding, offline CPU parsing, and `ClearTrace` behavior. Uses a heavily mocked `Tracefs` to isolate file contents and side effects.

Important coverage: validates fast path when all CPUs are online, selective clearing for known offline CPUs, full fallback clearing when offline CPU discovery fails, and robust parsing of `/sys/devices/system/cpu/offline`. Study note: the tests clarify that `GetCpuBufferSizeInPages` tolerates root-instance strings like `7 (expanded: 1408)`.
