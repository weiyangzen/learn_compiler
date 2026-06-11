# Research: sources/perfetto/src/trace_processor/importers/archive/gzip_trace_parser.h

Source group: `group-007502-c87c09b82021`
Grouped report: `Docs/researches/groups/group-007502-c87c09b82021_research.md`

## `sources/perfetto/src/trace_processor/importers/archive/gzip_trace_parser.h`
- Purpose: declares the gzip wrapper reader.
- Important symbols: constructors for context-owned forwarding mode vs explicit inner-reader mode; `ParseUnowned` allows decompression from raw pointers.
- Integration role: reusable decompression layer ahead of any chunked trace parser.
- Risks/study notes: internal state tracks both decompressor input and output stream boundaries, so callers must eventually call `OnPushDataToSorter` for corruption/incompleteness checks.
