# Research: sources/llvm-project/llvm/test/MC/AArch64/coff-separator.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/coff-separator.s`
Purpose: verifies semicolon statement separation on Windows AArch64 assembly lines. It checks `nop; nop` parses as two instructions for both GNU and MSVC triples; risk is target-specific lexer divergence.
