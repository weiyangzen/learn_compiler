# Research: sources/llvm-project/llvm/test/MC/LoongArch/lbt/x86-jump.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lbt/x86-jump.s`
Purpose: checks x86-translation control helpers `setx86j`, `setx86loope`, and `setx86loopne`. Role: regression for a tiny but ABI-visible extension surface in disassembly/encoding. Study note: the loop helpers show that some x86 control semantics are surfaced directly as LoongArch extension mnemonics.
