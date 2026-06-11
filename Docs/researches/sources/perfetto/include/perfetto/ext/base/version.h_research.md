# Research: sources/perfetto/include/perfetto/ext/base/version.h

Source group: `group-007462-9cd85271ead4`
Grouped report: `Docs/researches/groups/group-007462-9cd85271ead4_research.md`

## `sources/perfetto/include/perfetto/ext/base/version.h`
Purpose: exposes build/version identity strings. Important symbols: `GetVersionString()` and `GetVersionCode()`. Integration role: lets tools compare build provenance without parsing detailed metadata. Study note: comments explicitly say the string formats are approximate and unstable for parsing.
