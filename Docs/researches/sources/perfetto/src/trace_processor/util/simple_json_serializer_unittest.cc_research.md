# Research: sources/perfetto/src/trace_processor/util/simple_json_serializer_unittest.cc

Source group: `group-007541-d8ea94f6f120`
Grouped report: `Docs/researches/groups/group-007541-d8ea94f6f120_research.md`

## `sources/perfetto/src/trace_processor/util/simple_json_serializer_unittest.cc`
- Purpose: validates end-to-end wrapper behavior for primitive values, escaping, nested arrays/dicts, large unsigned integers, and special double encodings.
- Important symbols: `Complex` covers most of the surface in a single nested builder example; `SpecialDoubles` documents that NaN and infinities serialize as JSON strings.
- Dependencies: GTest/GMock plus `<limits>`/`<cmath>`.
- Integration role: acts as usage documentation for the callback style and confirms that the wrapper preserves low-level serializer semantics.
- Risks: tests only check substrings rather than exact JSON, so ordering/format regressions outside the asserted fragments could slip through; no coverage for generic `Add`/`Append` beyond the top-level `SerializeJson` callback.
- Study notes: the special-double behavior is a contract inherited from `JsonSerializer`, not an RFC-8259 numeric representation.
