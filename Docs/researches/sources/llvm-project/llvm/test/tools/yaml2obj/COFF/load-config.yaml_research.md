# Research: sources/llvm-project/llvm/test/tools/yaml2obj/COFF/load-config.yaml

Source group: `group-007192-76c02df5782a`
Grouped report: `Docs/researches/groups/group-007192-76c02df5782a_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/COFF/load-config.yaml`
Purpose: exhaustive COFF `LoadConfig` structured-data coverage across 64-bit, 32-bit, defaulted, oversized, undersized, and invalid-size cases. Important symbols/config: `OptionalHeader.LoadConfigTable`, `.rdata` `StructuredData: - LoadConfig: ...`, many Guard/CF/XFG fields, and targeted negative checks (`unknown key`, `Size must be at least 4`). Integration role: primary schema test for structured PE load-config serialization. Risk/study note: size-dependent field availability is the main subtlety; later fields are only legal when `Size` reaches them.
