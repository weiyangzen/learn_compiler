# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/zvfbfwma.s

Source group: `group-006940-7a0c0a1b5b9f`
Grouped report: `Docs/researches/groups/group-006940-7a0c0a1b5b9f_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvfbfwma.s`
Purpose: Positive coverage for vector BF16 widening multiply-add.
Important symbols/configuration: Requires `+zvfbfwma`; tests `vfwmaccbf16.vv` and `.vf`, masked and unmasked, on both 32/64-bit targets.
Dependencies/integration: Covers encoding, disassembly, and missing-extension diagnostics for `Zvfbfwma`.
Risks/study notes: The `.vf` form demonstrates scalar FPR integration into vector BF16 instructions.
