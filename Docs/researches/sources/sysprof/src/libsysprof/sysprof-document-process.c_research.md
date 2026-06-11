# Research: sources/sysprof/src/libsysprof/sysprof-document-process.c

Source group: `group-007634-b7217a683049`
Grouped report: `Docs/researches/groups/group-007634-b7217a683049_research.md`

## `sources/sysprof/src/libsysprof/sysprof-document-process.c`
Process frame subtype backed by optional `SysprofProcessInfo`, exposing command line, exit time, duration, mounts, memory maps, thread list, and a display title. Important integration is with symbol/process bookkeeping; if `process_info` is absent, each list accessor creates a fresh empty list store, which is safe but means object identity is unstable across calls.
