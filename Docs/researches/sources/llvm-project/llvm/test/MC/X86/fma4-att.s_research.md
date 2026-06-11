# Research: sources/llvm-project/llvm/test/MC/X86/fma4-att.s

Source group: `group-006983-39f8604b52ff`
Grouped report: `Docs/researches/groups/group-006983-39f8604b52ff_research.md`

## `sources/llvm-project/llvm/test/MC/X86/fma4-att.s`
Purpose: AT&T encoding matrix for AMD-style four-operand FMA4 instructions. Important symbols/config: `vfmadd*`, `vfmsub*`, `vfnmadd*`, `vfnmsub*`, `vfmaddsub*`, `vfmsubadd*`, scalar and packed, XMM/YMM, and both register/memory permutations. Integration role: checks parser and encoder handling of true four-operand VEX forms, including the immediate trailing operand selector byte. Risk/study note: valuable contrast with FMA3 because operand routing rules differ materially.
