# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p2/fmop4a-fp8-fp16-widening.s

Source group: `group-006727-4a859cd6a273`
Grouped report: `Docs/researches/groups/group-006727-4a859cd6a273_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/fmop4a-fp8-fp16-widening.s`
- Purpose: positive encode/decode test for FP8-to-FP16 widening `fmop4a`.
- Key symbols/config: covers scalar/list permutations, exact encodings, missing-feature diagnostics mentioning both `sme-f8f16` and `sme-mop4`, and round-trip disassembly.
- Integration role: visible contract for this specific FP8 widening encoding family.
- Risks/study notes: only `fmop4a` is present here, so `a`/`s` opcode differences must be inferred by comparison with other files.
