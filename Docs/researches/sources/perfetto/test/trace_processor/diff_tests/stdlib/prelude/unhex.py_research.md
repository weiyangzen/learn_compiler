# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/prelude/unhex.py

Source group: `group-007568-cf3506f4c982`
Grouped report: `Docs/researches/groups/group-007568-cf3506f4c982_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/prelude/unhex.py`
- Purpose/integration: tests the `unhex` helper across prefixed/unprefixed input, whitespace, case normalization, zero, NULL, and a larger numeric value.
- Risks/study notes: behavior is integer-oriented rather than blob-oriented, and permissive trimming/case handling are part of the public contract pinned here.
