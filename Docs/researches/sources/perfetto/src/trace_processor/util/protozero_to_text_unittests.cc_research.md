# Research: sources/perfetto/src/trace_processor/util/protozero_to_text_unittests.cc

Source group: `group-007541-d8ea94f6f120`
Grouped report: `Docs/researches/groups/group-007541-d8ea94f6f120_research.md`

## `sources/perfetto/src/trace_processor/util/protozero_to_text_unittests.cc`
- Purpose: validates text serialization across schema-aware values, unknown/mismatched fields, packed decoding, escaping, nested formatting, and extra-byte reporting.
- Important symbols: `ProtozeroToTextTestMessageTest` provides reusable descriptor setup; tests assert both exact full strings and prefix matches where floating-point formatting is platform-sensitive.
- Dependencies: same general test fixture pattern as the JSON tests, using generated example protos and GTest/GMock.
- Integration role: captures intended human-readable output conventions: repeated packed values become repeated lines, unknown fixed fields use zero-padded hex, extra trailing bytes are emitted as `# Extra bytes` comments, and unsupported packed types emit a comment before raw rendering.
- Risks surfaced by tests: output is intentionally not identical to `protoc --decode` on malformed inputs; comments in tests note that Perfetto chooses partial/best-effort output where protoc may fail hard.
- Study notes: compare these tests against the JSON suite to understand deliberate serializer differences rather than accidental inconsistencies.
