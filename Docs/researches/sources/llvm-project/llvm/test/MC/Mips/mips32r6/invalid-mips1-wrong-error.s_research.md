# Research: sources/llvm-project/llvm/test/MC/Mips/mips32r6/invalid-mips1-wrong-error.s

Source group: `group-006926-089ece8e74c7`
Grouped report: `Docs/researches/groups/group-006926-089ece8e74c7_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips32r6/invalid-mips1-wrong-error.s`
Negative test for `mips32r6` that documents currently wrong diagnostics rather than correct ISA behavior. It checks legacy/coprocessor instructions like `bc2f`, `bc2t`, `lwl/lwr/swl/swr`, `swre`, `lwc3`, and `swc3`, with `FileCheck` expecting either `unknown instruction` or another known-bad error class. This file is an integration guard for present diagnostic behavior; risk is that real diagnostic fixes require coordinated updates here instead of silent drift.
