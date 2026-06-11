# Research: sources/llvm-project/llvm/test/MC/LoongArch/Misc/unaligned-nops.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/Misc/unaligned-nops.s`
Purpose: verifies alignment fill behavior when the location is not instruction-aligned before `.p2align 3`. The disassembly shows raw byte fill for the initial unaligned byte and a later inserted `nop` once instruction alignment is reached. Role: regression test for mixed byte/instruction padding semantics. Study note: this contrasts with `aligned-nops.s`, where the pad is entirely in whole instructions.
