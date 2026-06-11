# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/bfclamp.s

Source group: `group-006715-88f45f5605ff`
Grouped report: `Docs/researches/groups/group-006715-88f45f5605ff_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfclamp.s`
Positive tests for `bfclamp` with `+sme2,+sve-b16b16`, covering pair and quad destination lists plus two scalar `.h` operands, and validating encoding, canonical disassembly, feature gating, and unknown-op fallback. Study note: the visible operand shape is simple, so this file is mainly an opcode/pretty-printer regression check rather than broad parser coverage.
