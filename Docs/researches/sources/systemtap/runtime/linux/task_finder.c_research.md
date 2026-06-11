# Research: sources/systemtap/runtime/linux/task_finder.c

Source group: `group-007657-7e512726aee1`
Grouped report: `Docs/researches/groups/group-007657-7e512726aee1_research.md`

## `sources/systemtap/runtime/linux/task_finder.c`
- Thin gating wrapper for process/task tracking support.
- If `HAVE_TASK_FINDER` is defined, it includes `task_finder2.c`; otherwise it hard-errors unless stubs are selected via the surrounding runtime include logic.
- Integration role: compile-time selection point between real process tracking and failure stubs.
- Study note: nearly all behavior lives in `task_finder2.c` or `task_finder_stubs.c`.
