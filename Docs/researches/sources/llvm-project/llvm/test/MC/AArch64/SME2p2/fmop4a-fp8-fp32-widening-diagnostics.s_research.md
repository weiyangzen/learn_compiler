# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p2/fmop4a-fp8-fp32-widening-diagnostics.s

Source group: `group-006727-4a859cd6a273`
Grouped report: `Docs/researches/groups/group-006727-4a859cd6a273_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/fmop4a-fp8-fp32-widening-diagnostics.s`
- Purpose: negative tests for FP8-to-FP32 widening `fmop4a`.
- Key coverage: same operand-shape rules as the FP8-to-FP16 file, but destination tile must be `za?.s`; catches bad tile range, bad source bank, bad list length, and suffix mismatches.
- Dependencies: `+sme-mop4,+sme-f8f32`.
- Risks/study notes: useful for separating destination-width validation from source-element validation.
