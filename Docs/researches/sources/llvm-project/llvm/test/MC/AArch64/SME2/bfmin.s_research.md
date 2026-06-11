# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/bfmin.s

Source group: `group-006715-88f45f5605ff`
Grouped report: `Docs/researches/groups/group-006715-88f45f5605ff_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfmin.s`
Positive `bfmin` encode/disassemble tests, covering pair and quad tuple forms plus scalar and tuple third operands, with feature-gating and unknown-op checks. The integration role matches `bfmax.s`: keep assembler, disassembler, and opcode tables aligned across the visible operand families.
