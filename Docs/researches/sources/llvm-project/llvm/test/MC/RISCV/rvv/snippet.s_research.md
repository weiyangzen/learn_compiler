# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/snippet.s

Source group: `group-006939-3b571b0d8e4b`
Grouped report: `Docs/researches/groups/group-006939-3b571b0d8e4b_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/snippet.s`
Purpose: integration-style example copied from the RISC-V vector spec, showing realistic loop code using `vsetvli`, loads, widening multiply, shift, store, and scalar loop control. Important symbols are the exact disassembly checks with full 32-bit instruction words, not just byte-array encodings. Integration role: validates that a spec-style sequence assembles and disassembles exactly as expected, bridging isolated opcode tests and realistic usage. Study note: this is the best visible file for understanding how `vsetvli` and data movement combine in ordinary vectorized loops.
