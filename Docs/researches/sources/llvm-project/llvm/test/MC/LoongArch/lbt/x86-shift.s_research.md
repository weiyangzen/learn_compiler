# Research: sources/llvm-project/llvm/test/MC/LoongArch/lbt/x86-shift.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lbt/x86-shift.s`
Purpose: broad coverage for x86-translation rotate/shift helpers, both register and immediate, across `rcl/rcr/rotl/rotr/sll/srl/sra` width variants. Role: protects a large, repetitive extension opcode table. Study note: this mirrors the organization of the ARM shift helper file but spans more families.
