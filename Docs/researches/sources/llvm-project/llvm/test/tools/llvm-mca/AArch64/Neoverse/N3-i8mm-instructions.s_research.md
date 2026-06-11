# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/N3-i8mm-instructions.s

Source group: `group-007040-f202b55a54fd`
Grouped report: `Docs/researches/groups/group-007040-f202b55a54fd_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/N3-i8mm-instructions.s`

Purpose: instruction-table test for the AArch64 integer 8-bit matrix-multiply and mixed-sign dot-product family on Neoverse N3.

Important symbols/configuration: checked opcodes are `smmla`, `sudot`, `ummla`, `usdot`, and `usmmla`, including both lane-indexed and full-register forms where shown. Every listed instruction is modeled identically: `1` uOp, `3` cycles latency, `0.50` reciprocal throughput.

Dependencies/integration role: depends on `%p/../Inputs/i8mm-instructions.s`, `llvm-mca`, and `FileCheck`. This file anchors the N3 execution model for these I8MM instructions and ensures the scheduling tables treat them consistently.

Risks: the uniformity is the main assertion. If a future model differentiates lane forms from full-register forms, or signed/mixed-sign/matrix forms from each other, this file will need coordinated updates. Resource pressure is evenly split between `N3UnitV0` and `N3UnitV1` at `0.50/0.50` per instruction, so any move to asymmetric placement would also trip it.

Study notes: this is the simplest of the instruction-table files here; it effectively states that N3 treats the visible I8MM family as one performance class.
