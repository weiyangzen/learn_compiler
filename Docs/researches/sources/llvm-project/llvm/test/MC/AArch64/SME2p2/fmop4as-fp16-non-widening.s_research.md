# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p2/fmop4as-fp16-non-widening.s

Source group: `group-006727-4a859cd6a273`
Grouped report: `Docs/researches/groups/group-006727-4a859cd6a273_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/fmop4as-fp16-non-widening.s`
- Purpose: positive encoding test for non-widening FP16 `fmop4a`/`fmop4s`.
- Key coverage: all four operand organizations, `za?.h` destinations, explicit encodings, and feature requirement text `sme-f16f16 sme-mop4`.
- Integration role: ensures non-widening FP16 paths survive both assembly and objdump round-trips.
- Risks/study notes: compare with the BFMOP4 non-widening file to see the same structural operand rules applied to a different opcode space.
