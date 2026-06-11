# Research: sources/llvm-project/llvm/test/MC/AArch64/CSSC/abs_32.s

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/CSSC/abs_32.s`
Purpose: positive test for 32-bit CSSC `abs`. Important cases cover regular registers and `wzr`, with checks for encoding, disassembly, and the expected “instruction requires: cssc” error when feature support is absent. Dependencies/integration: `llvm-mc`, `llvm-objdump`, `-mattr=+v9.4a`. Risks/study notes: minimal opcode coverage; the real subject is feature-gated scalar CSSC support.
