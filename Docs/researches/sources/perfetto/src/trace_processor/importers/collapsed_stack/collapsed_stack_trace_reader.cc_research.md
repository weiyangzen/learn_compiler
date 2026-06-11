# Research: sources/perfetto/src/trace_processor/importers/collapsed_stack/collapsed_stack_trace_reader.cc

Source group: `group-007503-a8c228863ceb`
Grouped report: `Docs/researches/groups/group-007503-a8c228863ceb_research.md`

## `sources/perfetto/src/trace_processor/importers/collapsed_stack/collapsed_stack_trace_reader.cc`
Purpose: parses newline-delimited collapsed stack samples and converts them into aggregate profile/sample rows.

Important symbols/configuration:
- `Parse` buffers arbitrary chunks in `reader_`, splits on `\n`, and parses complete lines only.
- `OnPushDataToSorter` flushes a final unterminated line.
- `ParseLine` trims whitespace, ignores blank/comment lines, splits `"frame1;frame2 ... count"` into stack and count, interns frames, builds a callsite chain, then inserts an aggregate sample.

Dependencies/integration:
- Lazily creates one aggregate profile row via `mutable_aggregate_profile_table()`.
- Creates a dummy mapping through `mapping_tracker->CreateDummyMapping("[collapsed_stack]")`.
- Uses `stack_profile_tracker->InternCallsite` to reconstruct root-to-leaf callsite hierarchy.

Risks/study notes:
- Malformed lines and invalid counts are silently skipped; import loss is intentionally non-fatal.
- `rfind(' ')` means stack text cannot contain a trailing space-delimited suffix except the count.
- Counts are stored as `double`; large integer sample counts may lose precision at extreme scale.
