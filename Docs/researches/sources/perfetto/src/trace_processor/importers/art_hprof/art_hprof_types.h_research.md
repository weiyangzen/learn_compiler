# Research: sources/perfetto/src/trace_processor/importers/art_hprof/art_hprof_types.h

Source group: `group-007502-c87c09b82021`
Grouped report: `Docs/researches/groups/group-007502-c87c09b82021_research.md`

## `sources/perfetto/src/trace_processor/importers/art_hprof/art_hprof_types.h`
- Purpose: type/enum definitions for HPROF tags, heap sub-tags, field types, object types, and the file header.
- Important symbols: `HprofTag`, `HprofHeapRootTag`, `HprofHeapTag`, `FieldType`, `ObjectType`, and mutable `HprofHeader`.
- Integration role: shared low-level schema between the builder, resolver, model, and parser.
- Risks/study notes: root-tag coverage includes Android-specific values; default `HprofHeader::id_size_` is 4, so forgetting to parse a real header can silently bias subsequent reads.
