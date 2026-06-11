# Research: sources/llvm-project/llvm/test/MC/RISCV/compress-debug-info.s

Source group: `group-006933-e0d7bb5091e2`
Grouped report: `Docs/researches/groups/group-006933-e0d7bb5091e2_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/compress-debug-info.s`
Purpose: ensures instruction compression preserves emitted debug location info. Important configuration is `-g`; the single instruction `addi a0, a1, 0` becomes `c.mv a0, a1` when `+c` is enabled, while `.loc` and `.debug_info` remain correct. Integration role: coupling test between compression and debug metadata emission. Risk/study note: this guards a subtle quality issue rather than relocation or encoding correctness.
