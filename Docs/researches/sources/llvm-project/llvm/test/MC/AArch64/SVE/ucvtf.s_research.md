# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ucvtf.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ucvtf.s`
Positive matrix for `ucvtf`, covering visible legal ladders `h<-h/s/d`, `s<-s/d`, and `d<-s/d`, all predicated with `/m`, plus legal `movprfx` composition. This file integrates as a conversion-table regression and is especially useful for studying which integer-to-float width transforms LLVM exposes in assembly syntax.
