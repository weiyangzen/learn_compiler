# Research: sources/perfetto/src/trace_processor/importers/perf/attrs_section_reader.h

Source group: `group-007511-1b2be5381232`
Grouped report: `Docs/researches/groups/group-007511-1b2be5381232_research.md`

## `sources/perfetto/src/trace_processor/importers/perf/attrs_section_reader.h`
Purpose: declares the attrs-section iterator helper. Important symbols: `Create`, `CanReadNext`, `ReadNext`, and private fields `reader_`, `num_attr_`, `attr_size_`. Dependencies/integration: bridges raw file sections to `PerfInvocation::Builder` assembly in the tokenizer. Risks/study notes: the interface is iterator-like but stateful and destructive; callers must respect `CanReadNext()` before `ReadNext()`.
