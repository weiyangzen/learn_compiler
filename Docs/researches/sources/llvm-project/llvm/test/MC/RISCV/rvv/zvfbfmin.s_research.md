# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/zvfbfmin.s

Source group: `group-006940-7a0c0a1b5b9f`
Grouped report: `Docs/researches/groups/group-006940-7a0c0a1b5b9f_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvfbfmin.s`
Purpose: Positive tests for vector BF16 conversion instructions.
Important symbols/configuration: Uses `+zvfbfmin`; covers narrowing `vfncvtbf16.f.f.w` and widening `vfwcvtbf16.f.f.v`, masked and unmasked, on both XLENs.
Dependencies/integration: Diagnostic intentionally mentions either `Zvfbfmin` or `Zvfofp8min`, reflecting shared opcode space/support logic.
Risks/study notes: This is a useful clue that some BF16 convert mnemonics are accepted under more than one extension umbrella in LLVM’s predicates.
