# Research: sources/llvm-project/llvm/test/MC/AArch64/CheckDataSymbol.s

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/CheckDataSymbol.s`
Purpose: verifies that the assembler emits an AArch64 `$d` data symbol in `.text` when data follows code. Important content is just `nop` then `.zero 4`; `llvm-readobj --symbols` is checked for a local `$d` symbol at value `0x4`. Dependencies/integration: `llvm-mc` and `llvm-readobj`. Risks/study notes: small but ABI-relevant for mapping symbols and mixed code/data disassembly.
