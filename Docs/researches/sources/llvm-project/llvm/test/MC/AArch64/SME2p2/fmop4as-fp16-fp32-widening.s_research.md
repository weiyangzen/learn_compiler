# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p2/fmop4as-fp16-fp32-widening.s

Source group: `group-006727-4a859cd6a273`
Grouped report: `Docs/researches/groups/group-006727-4a859cd6a273_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/fmop4as-fp16-fp32-widening.s`
- Purpose: positive encode/decode coverage for widening `fmop4a` and `fmop4s` from FP16 sources to FP32 ZA.
- Key symbols/config: verifies all operand-layout variants, exact encodings, missing-feature handling, and canonical disassembly formatting.
- Integration role: main positive MC coverage for FP16 widening MOP4 float ops.
- Risks/study notes: bit comments make the `a` vs `s` opcode delta easy to inspect.
