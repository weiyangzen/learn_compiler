# Research: sources/llvm-project/llvm/test/ObjectYAML/MachO/DWARF-debug_info.yaml

Source group: `group-006987-99fdb399e8c0`
Grouped report: `Docs/researches/groups/group-006987-99fdb399e8c0_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/MachO/DWARF-debug_info.yaml`
Purpose: comprehensive DWARFv4 `__debug_info` coverage for normal units, DWARF32/DWARF64 header encoding, multi-abbrev-table selection by `AbbrevTableID`, and a missing-table error. Important symbols are unit header fields (`Format`, `Length`, `Version`, `AbbrOffset`, `AddrSize`), entry `AbbrCode`/`Values`, and `BlockData`; integration role is central because `debug_info` depends on `debug_abbrev` structure and table-offset computation. Risk: this is the main semantic test for compilation-unit assembly, especially offset calculation and abbrev-table resolution.
