# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/RegSequence.td

Source group: `group-006990-6f0baedba971`
Grouped report: `Docs/researches/groups/group-006990-6f0baedba971_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/RegSequence.td`
Purpose: positive coverage for importing `REG_SEQUENCE` as both root and nested instruction, including temp-register construction, subreg immediates, and explicit RC constraints on assembled pieces. Important symbols are `sub0/sub1`, `SUBSOME_INSN`, `SOME_INSN`, and `REG_SEQUENCE`; risks are bad temp ordering, missing subreg operands, or using root-level constrain helpers where per-operand RC constraints are required.
