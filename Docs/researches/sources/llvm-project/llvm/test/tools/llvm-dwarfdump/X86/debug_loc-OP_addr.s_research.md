# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug_loc-OP_addr.s

Source group: `group-006998-4e0b67c5dafa`
Grouped report: `Docs/researches/groups/group-006998-4e0b67c5dafa_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug_loc-OP_addr.s`
- Purpose/role: positive test that a `.debug_loc` list containing `DW_OP_addr` prints the full absolute address in the location expression.
- Key points: the variable `a` references a loclist with one range `[0,1)` and expr `DW_OP_addr 0xdeadbeefbaadf00d`. It is a minimal loclist-to-DIE integration case.
