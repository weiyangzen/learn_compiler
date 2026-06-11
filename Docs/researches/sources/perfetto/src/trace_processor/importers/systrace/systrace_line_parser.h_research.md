# Research: sources/perfetto/src/trace_processor/importers/systrace/systrace_line_parser.h

Source group: `group-007517-f3a9fee2ed60`
Grouped report: `Docs/researches/groups/group-007517-f3a9fee2ed60_research.md`

## `sources/perfetto/src/trace_processor/importers/systrace/systrace_line_parser.h`
Purpose: declares the systrace semantic line parser. It stores context, an `RssStatTracker`, and several preinterned `StringId`s.

Dependencies: ftrace RSS stat tracker, systrace line model, and trace-processor context. Study note: the header exposes only `ParseLine`, so all event-specific branching stays in the `.cc`.
