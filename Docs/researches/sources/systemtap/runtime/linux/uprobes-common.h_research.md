# Research: sources/systemtap/runtime/linux/uprobes-common.h

Source group: `group-007657-7e512726aee1`
Grouped report: `Docs/researches/groups/group-007657-7e512726aee1_research.md`

## `sources/systemtap/runtime/linux/uprobes-common.h`
- Shared type declarations for the legacy uprobe subsystem.
- Defines `struct stap_uprobe`, `struct stap_uprobe_tf`, and `struct stap_uprobe_spec`, including SDT semaphore offsets, perf counter associations, and owning `stap_probe`.
- Declares the task_finder callback entry points implemented in `uprobes-common.c`.
- Integration role: contract between generated probe metadata and the legacy process-based uprobe runtime.
- Study note: `tfi` indexes into a separate finder array, so array order is part of the ABI between generated code and runtime.
