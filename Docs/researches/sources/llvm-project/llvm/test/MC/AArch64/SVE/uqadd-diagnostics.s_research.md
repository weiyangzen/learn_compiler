# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/uqadd-diagnostics.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uqadd-diagnostics.s`
Negative test for unsigned saturating add `uqadd`, covering invalid register numbers, vector-kind/width mismatches, the same immediate domains used by other saturating immediate ops (`.b` unshifted `[0,255]`; wider types permit `lsl #8` up to `65280`), and both predicated- and unpredicated-`movprfx` hazards. This file is a useful study companion to `sub-diagnostics.s` because the immediate-validation structure is nearly identical but the operation semantics differ.
