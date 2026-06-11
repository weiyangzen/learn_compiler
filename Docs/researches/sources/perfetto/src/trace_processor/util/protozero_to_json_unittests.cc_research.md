# Research: sources/perfetto/src/trace_processor/util/protozero_to_json_unittests.cc

Source group: `group-007541-d8ea94f6f120`
Grouped report: `Docs/researches/groups/group-007541-d8ea94f6f120_research.md`

## `sources/perfetto/src/trace_processor/util/protozero_to_json_unittests.cc`
- Purpose: exhaustive format-level validation of JSON output across scalar types, enums, unknown fields, repeated/packed encodings, nested messages, extra bytes, annotation emission, and descriptor-availability fallbacks.
- Important symbols: `ProtozeroToJsonTestMessageTest` centralizes test descriptor-pool setup from `kTestMessagesDescriptor`; standalone-build-only annotation coverage uses Chrome metric descriptors/options.
- Dependencies: generated protozero test messages, Perfetto track-event descriptors, JSON string utilities, and GTest/GMock.
- Integration role: serves as executable spec for how schema mismatches degrade: unknown enums become numbers, unknown field IDs become numeric JSON keys, non-existing top-level types still serialize raw fields, and packed decoding errors produce partial arrays plus `__error` when enabled.
- Risks surfaced by tests: output stability is strict string-based, so serializer whitespace/escaping changes are API-visible; there is no separate status channel, so correctness of inline error text matters for consumers and tests.
- Study notes: the tests make clear the asymmetry between JSON and text utilities: JSON groups repeated occurrences into arrays, while text prints repeated fields as multiple lines.
