# Research: sources/llvm-project/llvm/test/MC/X86/maskmovdqu.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/maskmovdqu.s`
Purpose: ensures `maskmovdqu` and `vmaskmovdqu` disassemble without a stray `addr32` in 32-bit mode and have stable encodings. Important config: both assembly-print and object-disassembly paths. Integration role: a focused regression on instruction printer noise; risk is mode-independent prefix printing leaking into i386 output.
