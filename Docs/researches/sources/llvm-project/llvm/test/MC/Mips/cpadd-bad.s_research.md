# Research: sources/llvm-project/llvm/test/MC/Mips/cpadd-bad.s

Source group: `group-006919-94d5407765a3`
Grouped report: `Docs/researches/groups/group-006919-94d5407765a3_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/cpadd-bad.s`
Purpose: negative parsing test for `.cpadd`. Important symbols/configuration: invalid register numbers, non-register tokens, and trailing garbage all produce specific diagnostics. Integration role: directive parser coverage for GP-related MIPS pseudo directives; risk is bad operand classification.
