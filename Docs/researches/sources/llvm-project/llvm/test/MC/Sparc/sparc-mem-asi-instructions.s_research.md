# Research: sources/llvm-project/llvm/test/MC/Sparc/sparc-mem-asi-instructions.s

Source group: `group-006943-74769fb4e9bb`
Grouped report: `Docs/researches/groups/group-006943-74769fb4e9bb_research.md`

## `sources/llvm-project/llvm/test/MC/Sparc/sparc-mem-asi-instructions.s`
Purpose: negative validation for alternate address space syntax. It covers malformed ASI tags, non-constant ASI operands, out-of-range ASI numbers, `%asi` being V9-only, and illegal addressing-mode/ASI combinations; integration role is robust parser diagnostics around a tricky SPARC-specific operand class.
