# Research: sources/llvm-project/llvm/test/MC/RISCV/rvzicond-invalid.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvzicond-invalid.s`
Purpose: negative tests for `+zicond` conditional-zero instructions. Important symbols/config: rejects operand modifiers on registers, invalid register names, immediates where registers are required, and too many/few operands for `czero.eqz/nez`. Dependencies/integration: tight parser validation for a small new instruction family; risk/study note: no feature-gating cases since `-mattr=+zicond` is present.
