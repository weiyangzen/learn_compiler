# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/fcvtnt-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/fcvtnt-diagnostics.s`
Purpose: negative checks for narrowing FP convert `fcvtnt`. It distinguishes “invalid operand” from “invalid element width” for some bad width pairs, rejects `/z` as needing `sve2p2/sme2p2`, restricts predicates, and rejects following `movprfx`. Integration role is parser/semantic coverage for narrowing conversions, especially the diagnostic split around unsupported destination sizes. Risk is that validator normalization could collapse these errors and break exact FileCheck expectations. Study note: the file highlights that `z0.b` destinations fail differently from other width mismatches.
