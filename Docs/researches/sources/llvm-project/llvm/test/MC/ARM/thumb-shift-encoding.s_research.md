# Research: sources/llvm-project/llvm/test/MC/ARM/thumb-shift-encoding.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/thumb-shift-encoding.s`
Purpose: stress-tests `printT2SOOperand()` formatting and encoding for shifted-register operands in Thumb2 ALU instructions. Only `sbc.w` and `and.w` are instantiated here, but the header comment ties the operand printer to many other opcodes. Risk: this is a narrow formatting/encoding regression test; any refactor of operand pretty-printing or shift canonicalization can break the exact expected assembly text.
