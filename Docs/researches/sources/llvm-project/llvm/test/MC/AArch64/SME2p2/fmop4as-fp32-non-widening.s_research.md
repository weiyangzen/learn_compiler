# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p2/fmop4as-fp32-non-widening.s

Source group: `group-006727-4a859cd6a273`
Grouped report: `Docs/researches/groups/group-006727-4a859cd6a273_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/fmop4as-fp32-non-widening.s`
- Purpose: positive encode/decode coverage for non-widening FP32 `fmop4a`/`fmop4s`.
- Key coverage: exercises representative low/mid/high register combinations across single and list forms; verifies feature gating and disassembly round-trip.
- Integration role: canonical MC test for FP32 non-widening floating MOP4 instructions.
- Risks/study notes: byte patterns start with `0x80`, contrasting with FP16 files that start with `0x81`, which helps spot element-width field placement.
