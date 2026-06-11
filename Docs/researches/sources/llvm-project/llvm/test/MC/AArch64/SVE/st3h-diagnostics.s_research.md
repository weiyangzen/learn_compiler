# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/st3h-diagnostics.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st3h-diagnostics.s`
Negative test for `st3h`, checking multiples-of-3 VL offsets `[-24,21]`, `lsl #1` scalar offsets, restricted predicates, exact three-register list shape, sequential stride, and `movprfx` rejection. This file is useful study material for how the assembler reports stride failures (`registers must have the same sequential stride`) on non-contiguous triplets.
