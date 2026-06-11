# Research: sources/llvm-project/llvm/test/MC/Mips/cpsetup-bad.s

Source group: `group-006919-94d5407765a3`
Grouped report: `Docs/researches/groups/group-006919-94d5407765a3_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/cpsetup-bad.s`
Purpose: negative parser and operand-type coverage for `.cpsetup`. Important symbols/configuration: rejects non-register function-address operands, invalid registers, invalid save-slot operands, and non-symbol third arguments including expressions like `foo+4`. Integration role: protects a complicated ABI-sensitive directive front-end; risk is accepting malformed setup specifications that later expand ambiguously.
