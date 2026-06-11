# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p2/smop4s-64.s

Source group: `group-006727-4a859cd6a273`
Grouped report: `Docs/researches/groups/group-006727-4a859cd6a273_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/smop4s-64.s`
- Purpose: positive encoding test for signed integer widening `smop4s` to 64-bit accumulation.
- Key coverage: `za?.d` destinations, half-precision sources, all operand organizations, explicit bytes, and feature gating with `sme-i16i64`.
- Integration role: completes signed MOP4S coverage across both accumulation widths.
- Risks/study notes: good companion to `sumop4s-64.s` for signed vs unsigned opcode comparison.
