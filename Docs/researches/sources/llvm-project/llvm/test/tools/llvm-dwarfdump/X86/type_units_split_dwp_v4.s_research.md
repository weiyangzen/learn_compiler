# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/type_units_split_dwp_v4.s

Source group: `group-007000-4a1756fcae66`
Grouped report: `Docs/researches/groups/group-007000-4a1756fcae66_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/type_units_split_dwp_v4.s`
Purpose: ensures `llvm-dwarfdump` can resolve a DWARF v4 type unit through a DWP TU index in split DWARF. The file hand-builds a skeleton CU in `.debug_info`, a variable-bearing split CU in `.debug_info.dwo`, a true type unit in `.debug_types.dwo` identified by `DW_AT_signature`, and companion pubnames/pubtypes/addr/line data; integration is with `llvm-dwp` packaging and type lookup, and the risk is bad signature/type-offset plumbing between skeleton, split CU, and type unit.
