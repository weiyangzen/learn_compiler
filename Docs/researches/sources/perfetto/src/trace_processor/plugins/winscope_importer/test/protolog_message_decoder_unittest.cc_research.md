# Research: sources/perfetto/src/trace_processor/plugins/winscope_importer/test/protolog_message_decoder_unittest.cc

Source group: `group-007533-840bb0011f33`
Grouped report: `Docs/researches/groups/group-007533-840bb0011f33_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/test/protolog_message_decoder_unittest.cc`
- Purpose: unit-tests ProtoLog message decoding, collision handling, tag collision/missing cases, and parameter mismatch accounting.
- Important coverage: single-message decode, collision resolved by parameter signature, unresolved collision with multiple/no matches, group-tag collision and missing tag fallbacks, missing param substitution.
- Dependencies: manually constructed `TraceProcessorContext`, `TraceStorage`, stats/global/machine trackers, GTest/GMock.
- Integration role: validates the decoder in isolation from packet parsing.
- Risks: tests do not cover every format specifier or escaped percent handling.
- Study notes: setup shows the minimum context objects needed to use `StatsTracker` and storage-backed components in isolation.
