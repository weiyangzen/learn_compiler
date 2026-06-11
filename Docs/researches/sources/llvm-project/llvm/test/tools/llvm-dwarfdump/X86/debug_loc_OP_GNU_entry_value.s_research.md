# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug_loc_OP_GNU_entry_value.s

Source group: `group-006998-4e0b67c5dafa`
Grouped report: `Docs/researches/groups/group-006998-4e0b67c5dafa_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug_loc_OP_GNU_entry_value.s`
- Purpose/role: positive expression-printing test for GNU extension `DW_OP_GNU_entry_value` inside a `.debug_loc` entry.
- Key points: the op wraps `DW_OP_reg5` and is followed by `DW_OP_stack_value`. This isolates decoding of nested-entry-value expressions for GNU dialect DWARF.
