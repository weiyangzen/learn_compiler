# Research: sources/perfetto/src/trace_processor/importers/systrace/systrace_line.h

Source group: `group-007517-f3a9fee2ed60`
Grouped report: `Docs/researches/groups/group-007517-f3a9fee2ed60_research.md`

## `sources/perfetto/src/trace_processor/importers/systrace/systrace_line.h`
Purpose: POD-like container for one tokenized systrace line. It stores `ts`, `pid`, `cpu`, and raw strings for task, tgid, event name, and args.

Study note: `alignas(8)` on the struct suggests attention to packed storage/alignment, likely because many lines can be buffered.
