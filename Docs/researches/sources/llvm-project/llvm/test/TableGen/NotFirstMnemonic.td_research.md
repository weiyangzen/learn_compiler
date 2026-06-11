# Research: sources/llvm-project/llvm/test/TableGen/NotFirstMnemonic.td

Source group: `group-006991-68423cbea2bd`
Grouped report: `Docs/researches/groups/group-006991-68423cbea2bd_research.md`

## `sources/llvm-project/llvm/test/TableGen/NotFirstMnemonic.td`
Purpose: tests asm parsing when mnemonic is not the first token and optional operands exist. Important symbols are `ArchParser` with `HasMnemonicFirst = 0`, `OptinalAsmOperand`, `OptinalOperand`, and instruction `foo`; dependency is asm matcher generation. Integration role: checks optional-operand masks, default counting, and matcher bookkeeping for unconventional asm syntax `"$optinalOp\tfoo"`. Risk/study note: comments and identifiers preserve the `Optinal` typo, so downstream checks depend on that spelling.
