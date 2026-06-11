# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p2/fmop4as-fp16-fp32-widening-diagnostics.s

Source group: `group-006727-4a859cd6a273`
Grouped report: `Docs/researches/groups/group-006727-4a859cd6a273_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/fmop4as-fp16-fp32-widening-diagnostics.s`
- Purpose: negative tests for widening FP16-to-FP32 `fmop4a` and `fmop4s`.
- Key coverage: destination must be `za?.s`, source operands/lists must be even half-precision registers in the right banks, and vector lists must be exactly 2 consecutive vectors.
- Dependencies: assembled with `+sme-mop4`.
- Risks/study notes: diagnostic text is slightly less specific in a few lines (“invalid matrix operand”), so matcher behavior may be broader than the explicit comments imply.
