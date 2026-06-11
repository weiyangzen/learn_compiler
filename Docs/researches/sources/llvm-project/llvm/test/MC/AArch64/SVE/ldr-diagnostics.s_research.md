# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ldr-diagnostics.s

Source group: `group-006733-8abb3f50d286`
Grouped report: `Docs/researches/groups/group-006733-8abb3f50d286_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldr-diagnostics.s`
Purpose: negative tests for SVE `ldr` of full Z and P registers. It fixes the allowed `mul vl` immediate range to `[-256, 255]` and rejects element-suffixed Z operands like `z0.b`. Risk: this file locks down that SVE `ldr zN` expects an unsuffixed scalable vector register, not lane-typed syntax.
