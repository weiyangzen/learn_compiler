# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p2/ftmopa.s

Source group: `group-006727-4a859cd6a273`
Grouped report: `Docs/researches/groups/group-006727-4a859cd6a273_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/ftmopa.s`
- Purpose: positive encoding test for `ftmopa` across four precision modes.
- Key coverage: 2-way FP8->FP16, 2-way FP16->FP32, 4-way FP8->FP32, and non-widening FP16/FP32 cases; each checks encoding, required features, disassembly, and re-encoding.
- Integration role: central MC validation for floating TMOP opcode selection by element type and accumulation width.
- Risks/study notes: this is the best single file here for understanding how the same operand skeleton maps onto multiple feature combinations.
