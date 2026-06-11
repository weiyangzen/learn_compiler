# Research: sources/systemtap/runtime/stat.h

Source group: `group-007658-4766e00d9a56`
Grouped report: `Docs/researches/groups/group-007658-4766e00d9a56_research.md`

## `sources/systemtap/runtime/stat.h`
Defines the public stat/histogram data structures, operation flags, and histogram enums used by both runtime and translator-generated code. Key items are `STAT_OP_*`, `KEY_MAPENTRIES` / `KEY_STAT_WRAP` / `KEY_HIST_TYPE`, `struct stat_data` with flexible `histogram[]`, and `struct _Hist`. Integration role is the ABI contract for stats storage and tagged configuration; study note: kernel/dyninst-specific `stat_runtime.h` supplies the actual `Stat` wrapper and allocation/locking implementation.
