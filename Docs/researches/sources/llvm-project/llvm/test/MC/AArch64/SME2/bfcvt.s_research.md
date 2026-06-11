# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/bfcvt.s

Source group: `group-006715-88f45f5605ff`
Grouped report: `Docs/researches/groups/group-006715-88f45f5605ff_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfcvt.s`
Positive `bfcvt` encode/disassemble coverage under `+sme2`, using four representative register combinations from low to high registers. Integration-wise this is a focused opcode smoke test for the assembler/disassembler path; risk is that operand-space coverage is intentionally sparse.
