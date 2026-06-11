# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/fcvtnt_z.s

Source group: `group-006742-2ae1bc7094f3`
Grouped report: `Docs/researches/groups/group-006742-2ae1bc7094f3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/fcvtnt_z.s`
Positive coverage for `fcvtnt` across `s<-d` and `h<-s` top-half narrowing forms. It uses the usual asm/object/disasm/roundtrip checks and protects both encoder bits and pretty-printer spelling for this subset of FP conversions.
