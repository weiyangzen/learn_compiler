# Research: sources/perfetto/src/trace_processor/importers/common/symbol_tracker.h

Source group: `group-007504-e24be2ffc129`
Grouped report: `Docs/researches/groups/group-007504-e24be2ffc129_research.md`

## `sources/perfetto/src/trace_processor/importers/common/symbol_tracker.h`
Declares the symbol tracker and its `Dso` struct containing load bias, symbol range map, and “absolute symbol” mode. Integration role is post-import enrichment of frame names for profiler data. Study note: symbol sources are entirely in-memory structures exposed via mutable accessors, so population is expected from other import components.
