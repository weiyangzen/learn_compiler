# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/uxth.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uxth.s`
Positive test for predicated zero-extend-halfword into `.s/.d` destinations. It covers the same assembler/objdump/feature-gating matrix as `uxtb`, with study value in the width-dependent opcode field and shared MOVPRFX behavior.
