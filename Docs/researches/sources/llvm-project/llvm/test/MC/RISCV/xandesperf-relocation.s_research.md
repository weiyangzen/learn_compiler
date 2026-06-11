# Research: sources/llvm-project/llvm/test/MC/RISCV/xandesperf-relocation.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xandesperf-relocation.s`
Purpose: verifies relocation emission for Andes vendor branch instructions referencing symbols. Important symbols/config: `nds.bbc/bbs/beqc/bnec foo`, with paired `R_RISCV_VENDOR ANDES` and `R_RISCV_NDS_BRANCH_10 foo`. Dependencies/integration: checks both displayed symbolic assembly and object relocation plumbing; risk/study note: good complement to the raw encoding tests.
