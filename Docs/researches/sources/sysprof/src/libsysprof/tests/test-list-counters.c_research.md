# Research: sources/sysprof/src/libsysprof/tests/test-list-counters.c

Source group: `group-007637-5e495b8cb239`
Grouped report: `Docs/researches/groups/group-007637-5e495b8cb239_research.md`

## `sources/sysprof/src/libsysprof/tests/test-list-counters.c`
- CLI that lists counters in a capture and optionally prints every recorded value.
- Important API coverage: `SysprofDocumentCounter` metadata plus typed accessors for `int64` and `double` counter values.
- Study note: good reference for counter-model consumer code and typed value decoding.
