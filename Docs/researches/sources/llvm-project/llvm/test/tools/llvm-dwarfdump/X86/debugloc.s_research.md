# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debugloc.s

Source group: `group-006998-4e0b67c5dafa`
Grouped report: `Docs/researches/groups/group-006998-4e0b67c5dafa_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debugloc.s`
- Purpose/role: positive legacy `.debug_loc` dump and verify test generated from optimized code with parameter location changes across instructions.
- Key points: two functions `foo`/`bar` share a CU-relative base and each parameter loclist switches from `DW_OP_reg5` to `DW_OP_reg0`; verification specifically checks no invalid `DW_AT_location` encoding is reported. This is a practical integration example tying `.text`, `.debug_loc`, `.debug_info`, and `.debug_pub*` together.
