# Research: sources/llvm-project/llvm/test/MC/RISCV/xandesvsinth-valid.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xandesvsinth-valid.s`
Purpose: positive-and-gated coverage for Andes small-int handling vector extension. Important symbols/config: `nds.vfwcvt.f.n/nu/b/bu.v` with optional `v0.t`, plus `nds.vle4.v`. Dependencies/integration: checks vector conversion/load mnemonics and mask bit handling; risk/study note: despite filename, it includes both conversion and load forms.
