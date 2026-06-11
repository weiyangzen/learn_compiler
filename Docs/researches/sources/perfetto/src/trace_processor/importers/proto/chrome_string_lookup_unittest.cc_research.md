# Research: sources/perfetto/src/trace_processor/importers/proto/chrome_string_lookup_unittest.cc

Source group: `group-007513-ae564947eb25`
Grouped report: `Docs/researches/groups/group-007513-ae564947eb25_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/chrome_string_lookup_unittest.cc`
Tests unspecified enums mapping to null, predefined friendly labels, generated fallback names when override suppression is enabled, and out-of-range handling. It uses `TraceStorage::GetString` to compare interned strings against expected C strings. This gives strong coverage of the constructor’s precomputed map behavior. Remaining gap is no test for every curated enum entry, only representative ones.
