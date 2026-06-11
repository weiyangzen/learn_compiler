# Research: sources/sysprof/src/libsysprof/sysprof-memory-usage.h

Source group: `group-007635-8233c2edefb6`
Grouped report: `Docs/researches/groups/group-007635-8233c2edefb6_research.md`

## `sources/sysprof/src/libsysprof/sysprof-memory-usage.h`
- Purpose: public constructor/type declaration for the memory-usage instrument.
- Key symbols: type macros and `sysprof_memory_usage_new()`.
- Dependencies/integration: returns a generic `SysprofInstrument *`.
- Risks/study notes: configuration is hardcoded; counter names and sampling cadence come from the implementation, not the header.
