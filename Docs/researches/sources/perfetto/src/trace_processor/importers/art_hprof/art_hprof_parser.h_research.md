# Research: sources/perfetto/src/trace_processor/importers/art_hprof/art_hprof_parser.h

Source group: `group-007502-c87c09b82021`
Grouped report: `Docs/researches/groups/group-007502-c87c09b82021_research.md`

## `sources/perfetto/src/trace_processor/importers/art_hprof/art_hprof_parser.h`
- Purpose: declares the top-level parser and its internal iterator plus HPROF-to-table ID maps.
- Important symbols: constants for record header layout, class-kind defaults, and iterator methods like `CanReadRecord`/`Shrink`.
- Integration role: unifies chunked input parsing with later storage population and row-ID backreferences.
- Risks/study notes: `TraceBlobViewIterator` comment says “Pushes more HPROF chunks in for parsin.” and its `ReadId` interface is narrow; extending to alternate ID widths would require coordinated changes.
