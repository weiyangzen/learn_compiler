# Research: sources/llvm-project/llvm/test/MC/LoongArch/lasx/maddw.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lasx/maddw.s`
Purpose: broad coverage for widening multiply-add instructions, including even/odd, signed/unsigned, and source-type-qualified forms such as `xvmaddwev.*` and `xvmaddwod.*`. Role: guards a dense matrix of LASX multiply-accumulate encodings. Study note: similar in structure to `addw.s`, but for multiply-add instead of plain add.
