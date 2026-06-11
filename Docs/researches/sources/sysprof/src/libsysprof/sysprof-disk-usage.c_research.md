# Research: sources/sysprof/src/libsysprof/sysprof-disk-usage.c

Source group: `group-007634-b7217a683049`
Grouped report: `Docs/researches/groups/group-007634-b7217a683049_research.md`

## `sources/sysprof/src/libsysprof/sysprof-disk-usage.c`
Implements a `SysprofInstrument` that polls `/proc/diskstats` every 500 ms with Dex async I/O, registers per-device counters through `SysprofCaptureWriter`, and publishes read/write deltas. It only emits total reads/writes despite parsing more fields, is Linux-procfs-specific, and the `"Combined"` counters knowingly double-count partition activity as noted by the in-code TODO.
