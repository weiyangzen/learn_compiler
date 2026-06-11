# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p1/fcvtl.s

Source group: `group-006726-6f49a8a15820`
Grouped report: `Docs/researches/groups/group-006726-6f49a8a15820_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p1/fcvtl.s`
Positive coverage for `fcvtl {zX.s,zY.s}, zN.h`, the opcode paired with `fcvt` but encoded distinctly. Dependencies and harness match the other MC tests: assembler, objdump, feature gating, and round-trip disassembly. Study note: comparing encodings with `fcvt.s` shows the operation bit toggled between the two related instructions.
