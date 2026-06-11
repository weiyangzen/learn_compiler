# Research: sources/llvm-project/llvm/test/MC/X86/gfni-att.s

Source group: `group-006983-39f8604b52ff`
Grouped report: `Docs/researches/groups/group-006983-39f8604b52ff_research.md`

## `sources/llvm-project/llvm/test/MC/X86/gfni-att.s`
Purpose: AT&T encoding test for GFNI scalar/vector affine transforms and multiply instructions. Important symbols/config: legacy `gf2p8affineinvqb`, `gf2p8affineqb`, `gf2p8mulb` and VEX `vgf2p8*` XMM/YMM forms, immediate byte `$7`, and rich displacement cases. Integration role: validates both legacy and VEX encodings plus memory addressing on newer crypto-like ops; risk/study note: no EVEX/ZMM or Intel-syntax coverage here.
