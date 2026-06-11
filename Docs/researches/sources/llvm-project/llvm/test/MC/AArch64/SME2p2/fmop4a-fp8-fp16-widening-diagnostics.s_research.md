# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p2/fmop4a-fp8-fp16-widening-diagnostics.s

Source group: `group-006727-4a859cd6a273`
Grouped report: `Docs/researches/groups/group-006727-4a859cd6a273_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/fmop4a-fp8-fp16-widening-diagnostics.s`
- Purpose: negative tests for widening FP8-to-FP16 `fmop4a`.
- Key coverage: destination must be half-precision ZA, sources are FP8 even-register operands/lists split across low (`z0..z14`) and high (`z16..z30`) banks; rejects malformed lists and suffix mismatches.
- Dependencies: `+sme-mop4,+sme-f8f16`.
- Risks/study notes: this file is a good reference for the operand matcher’s FP8 list-shape constraints.
