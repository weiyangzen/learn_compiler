# Research: sources/llvm-project/llvm/test/MC/Mips/eva/invalid-noeva.s

Source group: `group-006920-212276cf27df`
Grouped report: `Docs/researches/groups/group-006920-212276cf27df_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/eva/invalid-noeva.s`
Smaller no-EVA negative test for `tlbinv` and `tlbinvf` without `+eva`. It ensures removed/feature-gated TLB invalidation mnemonics report the generic “CPU feature not currently enabled” error across the same CPU matrix. Study note: unlike the previous file, this is zero-operand feature gating.
