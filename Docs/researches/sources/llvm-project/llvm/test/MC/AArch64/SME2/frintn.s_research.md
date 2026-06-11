# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/frintn.s

Source group: `group-006718-d5869322afa6`
Grouped report: `Docs/researches/groups/group-006718-d5869322afa6_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/frintn.s`
This positive suite verifies SME2 `frintn` encodings and disassembly for 2-register and 4-register `.s` vector lists. The dependency surface is minimal: `llvm-mc`, `llvm-objdump`, `FileCheck`, and `+sme2`. It complements the other `frint*` files by proving that opcode selection, not operand parsing, is what differs.
