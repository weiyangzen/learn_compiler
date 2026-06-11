# Research: sources/perfetto/src/protozero/filtering/message_tokenizer_unittest.cc

Source group: `group-007493-653779d4aadb`
Grouped report: `Docs/researches/groups/group-007493-653779d4aadb_research.md`

## `sources/perfetto/src/protozero/filtering/message_tokenizer_unittest.cc`
- Purpose: verifies tokenizer output on flat messages, nested messages, and invalid encodings.
- Coverage: repeated varints, large field IDs, fixed32/fixed64, strings treated as skipped payloads, nested len-delimited recursion, invalid oversized varints, invalid huge lengths, and unsupported wire type `0x3`.
- Dependencies: protozero message builders, scattered heap buffer, gtest.
- Integration role: regression guard for the low-level byte FSM that underpins `MessageFilter`.
- Risks/gaps: tests verify token streams and terminal error states, not performance or interaction with filter stack logic.
- Study notes: operator `<<` for `Token` makes failures readable; boundary IDs like `1000000` and `1<<28` are explicitly covered.
