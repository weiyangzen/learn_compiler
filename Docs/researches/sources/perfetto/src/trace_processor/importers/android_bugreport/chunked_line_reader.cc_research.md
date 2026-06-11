# Research: sources/perfetto/src/trace_processor/importers/android_bugreport/chunked_line_reader.cc

Source group: `group-007502-c87c09b82021`
Grouped report: `Docs/researches/groups/group-007502-c87c09b82021_research.md`

## `sources/perfetto/src/trace_processor/importers/android_bugreport/chunked_line_reader.cc`
- Purpose: generic adapter from chunked byte streams to newline-delimited `ParseLine` callbacks.
- Important symbols/config: `Append` stitches leftover fragments; `SpliceAtNewLine` splits at `\n`; `Parse` fast-paths the no-buffer case and preserves unterminated tail data in `buffer_`.
- Dependencies/integration: built on `ChunkedTraceReader`, `TraceBlob`, and `TraceBlobView`; reused by dumpstate/log-style text readers.
- Risks/study notes: returned `line` excludes the newline despite the comment in the header claiming inclusion; EOF leftovers are only surfaced through `EndOfStream`, not `ParseLine`.
