# Research: sources/llvm-project/llvm/test/ObjectYAML/MachO/null_string_entries.yaml

Source group: `group-006988-4803ef3cefc8`
Grouped report: `Docs/researches/groups/group-006988-4803ef3cefc8_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/MachO/null_string_entries.yaml`
Purpose: ensure symbol/string-table handling preserves empty string entries, including leading and trailing null strings. Important configuration is `LinkEditData.StringTable` with many `''` entries inside a realistic executable layout. Risk: deduplication, trimming, or off-by-one errors in string table reconstruction.
