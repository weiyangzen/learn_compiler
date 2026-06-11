# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p2/fmop4a-fp8-fp32-widening.s

Source group: `group-006727-4a859cd6a273`
Grouped report: `Docs/researches/groups/group-006727-4a859cd6a273_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/fmop4a-fp8-fp32-widening.s`
- Purpose: positive encoding test for FP8-to-FP32 widening `fmop4a`.
- Key coverage: all four operand-layout forms, exact bytes, feature-gated diagnostics, unknown-disassembly when `-sme-mop4`, and re-encoding.
- Integration role: establishes canonical printing for FP8 source operands with `za?.s` accumulation.
- Risks/study notes: compare byte patterns with the FP8-to-FP16 file to isolate destination-width opcode fields.
