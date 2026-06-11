# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/trn1.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/trn1.s`
Positive regression for `trn1` across all `z` widths and all predicate element widths (`p15.{b,h,s,d}`), with exact bytes and canonical disassembly. It integrates as a compact encoder/disassembler matrix for transpose/interleave-low behavior across both scalable data and predicate register classes.
