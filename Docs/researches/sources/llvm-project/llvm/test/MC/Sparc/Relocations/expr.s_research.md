# Research: sources/llvm-project/llvm/test/MC/Sparc/Relocations/expr.s

Source group: `group-006943-74769fb4e9bb`
Grouped report: `Docs/researches/groups/group-006943-74769fb4e9bb_research.md`

## `sources/llvm-project/llvm/test/MC/Sparc/Relocations/expr.s`
Purpose: expression folding and relocation formation for SPARC operands. It covers constant folding (`0x400|9`, shifts), symbol arithmetic (`symEnd-symStart`), relocation-bearing specifiers (`%hi(sym+10)`), addend-carrying calls/adds, OSA2011 `cwbe/cxbe` with `R_SPARC_5`, and `.` behaving like a temp symbol; risk is mixed absolute/reloc expression handling.
