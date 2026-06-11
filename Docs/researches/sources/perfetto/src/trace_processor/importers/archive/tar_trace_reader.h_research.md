# Research: sources/perfetto/src/trace_processor/importers/archive/tar_trace_reader.h

Source group: `group-007502-c87c09b82021`
Grouped report: `Docs/researches/groups/group-007502-c87c09b82021_research.md`

## `sources/perfetto/src/trace_processor/importers/archive/tar_trace_reader.h`
- Purpose: declares the TAR importer state machine and deferred file list.
- Important symbols: `Metadata`, `File`, `State`, and `ordered_files_`; parsing helpers return `StatusOr<ParseResult>`.
- Integration role: container reader implementation under the generic `ChunkedTraceReader` interface.
- Risks/study notes: declarations for `ParseLongName`/`ParsePadding` exist but are unused in the visible implementation, suggesting either planned refactoring or stale API surface.
