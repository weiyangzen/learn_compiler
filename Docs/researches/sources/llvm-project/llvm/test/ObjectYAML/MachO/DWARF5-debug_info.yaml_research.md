# Research: sources/llvm-project/llvm/test/ObjectYAML/MachO/DWARF5-debug_info.yaml

Source group: `group-006987-99fdb399e8c0`
Grouped report: `Docs/researches/groups/group-006987-99fdb399e8c0_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/MachO/DWARF5-debug_info.yaml`
Purpose: DWARFv5 version of the `debug_info` tests, including full round-trip and DWARF32/DWARF64 unit-header checks. Important configuration is `Version: 5`, `UnitType: DW_UT_compile`, and the same compilation-unit entry structure as the DWARFv4 fixture; integration role is verifying v5 header layout differences without changing the abbrev/value machinery. Risk/study note: the extra `UnitType` field is the main ABI difference this file pins down.
