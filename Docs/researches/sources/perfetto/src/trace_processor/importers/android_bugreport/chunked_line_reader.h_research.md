# Research: sources/perfetto/src/trace_processor/importers/android_bugreport/chunked_line_reader.h

Source group: `group-007502-c87c09b82021`
Grouped report: `Docs/researches/groups/group-007502-c87c09b82021_research.md`

## `sources/perfetto/src/trace_processor/importers/android_bugreport/chunked_line_reader.h`
- Purpose: declares the line-based adapter API over chunked trace reading.
- Important symbols: subclasses implement `ParseLine` and `EndOfStream`; `OnPushDataToSorter` flushes buffered leftovers.
- Integration role: standardizes incremental text parsing across importers that consume arbitrarily chunked blobs.
- Risks/study notes: header comment says newline is included in `line`, but implementation passes slices without `\n`; callers should trust observed behavior, not the comment.
