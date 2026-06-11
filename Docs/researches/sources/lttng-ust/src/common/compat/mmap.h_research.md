# Research: sources/lttng-ust/src/common/compat/mmap.h

Source group: `group-007369-e6d70537fddf`
Grouped report: `Docs/researches/groups/group-007369-e6d70537fddf_research.md`

## `sources/lttng-ust/src/common/compat/mmap.h`
Purpose: normalize `MAP_POPULATE` usage. It exports `LTTNG_MAP_POPULATE` as `MAP_POPULATE` only on Linux where available, otherwise `0`. Integration role is optional prefaulting of shared mappings without littering platform checks through the codebase. Risk: on non-Linux systems “populate” silently becomes a no-op.
