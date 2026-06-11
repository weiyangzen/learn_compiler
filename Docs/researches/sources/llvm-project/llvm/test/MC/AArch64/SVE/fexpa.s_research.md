# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fexpa.s

Source group: `group-006730-28ecb008d421`
Grouped report: `Docs/researches/groups/group-006730-28ecb008d421_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fexpa.s`
- Positive encoding/disassembly test for `fexpa` over `.h/.s/.d`.
- Feature gating is distinctive: valid with `+sve` or `+ssve-fexpa`, but not plain `+sme`; that is the main configuration detail this file protects.
- Study note: this file is a good reference for secondary feature bits beyond the baseline `sve`/`sme` pair used elsewhere.
