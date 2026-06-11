# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm64-unwind-pac.s

Source group: `group-007187-359102f36f2d`
Grouped report: `Docs/researches/groups/group-007187-359102f36f2d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm64-unwind-pac.s`
ARM64 explicit `.xdata` PAC test. Expected decoding shows `pacibsp` in the prologue and `autibsp` in the epilogue around stack adjustment and saved registers. It complements the packed PAC test by covering the non-packed opcode path.
