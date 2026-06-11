# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/prettyprint_type_units_split_v4.s

Source group: `group-006999-181a144dc947`
Grouped report: `Docs/researches/groups/group-006999-181a144dc947_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/prettyprint_type_units_split_v4.s`
Purpose: tests split-DWARF resolution of a type-unit-backed declaration under v4-style sections. Important pieces are the skeleton CU in `.debug_info`, the concrete CU in `.debug_info.dwo`, the type unit in `.debug_types.dwo`, GNU split-DWARF attributes, and variable `v1` referencing a declaration DIE resolved by signature. Dependencies are `.dwo` sections, `.debug_addr`, `.debug_gnu_pubnames`, and dwarfdump cross-unit resolution. Integration role is split-DWARF pretty-print correctness. Risk: multi-section coordination is fragile and easy to break with offset drift.
