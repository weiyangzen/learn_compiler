# Research: sources/llvm-project/llvm/test/MC/AArch64/neon-scalar-cvt.s

Source group: `group-006753-1611c6cd49de`
Grouped report: `Docs/researches/groups/group-006753-1611c6cd49de_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-scalar-cvt.s`
Purpose: broad scalar conversion test spanning integer<->FP, fixed-point immediates, narrowing (`fcvtxn`), and multiple rounding modes (`fcvtas`, `fcvtau`, `fcvtms`, `fcvtmu`, `fcvtns`, `fcvtnu`, `fcvtps`, `fcvtpu`, `fcvtzs`, `fcvtzu`). Important config is `+neon,+fullfp16`; dependencies include half/single/double scalar classes and exact immediate scaling rules. Integration role is one of the densest scalar MC coverage files because it validates many closely related mnemonics and encodings; risk is mostly that it exercises only valid immediates. Study note: this file is a compact map of AArch64 rounding-mode suffix conventions.
