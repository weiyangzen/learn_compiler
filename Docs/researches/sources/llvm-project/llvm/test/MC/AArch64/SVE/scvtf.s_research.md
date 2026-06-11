# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/scvtf.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/scvtf.s`
Positive test for `scvtf`; it enumerates all legal visible width combinations (`h<-h/s/d`, `s<-s/d`, `d<-s/d`) and legal `movprfx` usage. It integrates as a dense conversion-matrix spec backed by exact encodings; risk is high sensitivity to alias/pretty-print changes.
