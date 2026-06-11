# Research: sources/perfetto/src/trace_processor/importers/archive/zip_trace_reader.h

Source group: `group-007502-c87c09b82021`
Grouped report: `Docs/researches/groups/group-007502-c87c09b82021_research.md`

## `sources/perfetto/src/trace_processor/importers/archive/zip_trace_reader.h`
- Purpose: declares the ZIP container reader.
- Important symbols: `File` pairs `TraceFileTable::Id` with decompressed `TraceBlobView`; keeps `android_bugreport_reader_` and a parser list for post-extraction callbacks.
- Integration role: top-level archive importer for ZIP-based traces and bugreports.
- Risks/study notes: behavior splits sharply between “bugreport zip” and “generic zip”; downstream code must account for those different lifecycles.
