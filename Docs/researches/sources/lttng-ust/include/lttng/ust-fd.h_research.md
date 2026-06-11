# Research: sources/lttng-ust/include/lttng/ust-fd.h

Source group: `group-007368-f3ffcbd44aa6`
Grouped report: `Docs/researches/groups/group-007368-f3ffcbd44aa6_research.md`

## `sources/lttng-ust/include/lttng/ust-fd.h`
Purpose: fd-tracker and safe-close API exposed by `liblttng-ust-common`. Important symbols are tracker mutation/lock functions and safe wrappers for `close`, `fclose`, `closefrom`, and `close_range`. Integration role is coordinated fd lifecycle management around traced processes; risk is that callers must pass appropriate callback implementations and respect tracker locking discipline.
