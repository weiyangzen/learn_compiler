# Research: sources/llvm-project/llvm/test/MC/AArch64/coff-relocations.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/coff-relocations.s`
Purpose: broad COFF relocation matrix for ARM64 and ARM64EC. It covers `ADDR32`, `ADDR32NB`, `ADDR64`, branch/page/lo12/SECREL/SECTION/REL21/REL32 variants plus disassembly/addend expectations; integration is the main relocation lowering surface, and the risk is mismatches between encoded immediates, relocation kind, and symbol/addend pairing.
