# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug_expr_convert_generic.s

Source group: `group-006998-4e0b67c5dafa`
Grouped report: `Docs/researches/groups/group-006998-4e0b67c5dafa_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug_expr_convert_generic.s`
- Purpose/role: positive DWARF5 typed-expression test for generic `DW_OP_convert` with an inline type offset and `DW_OP_stack_value`.
- Key points: the variable `local` has exprloc `DW_OP_constu 0x7b, DW_OP_convert 0x0, DW_OP_stack_value`, with string/address tables using DWARF5 indexed forms. This is a clean counterpart to the malformed legacy convert test.
