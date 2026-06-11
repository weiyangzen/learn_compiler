# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fminv.s

Source group: `group-006730-28ecb008d421`
Grouped report: `Docs/researches/groups/group-006730-28ecb008d421_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fminv.s`
- Positive encoding/disassembly test for `fminv h/s/d`.
- Confirms legal scalar FP results, SVE/SME gating, and unknown decode behavior.
- Integration role is the minimum-side reduction analogue of `fmaxv.s`.
