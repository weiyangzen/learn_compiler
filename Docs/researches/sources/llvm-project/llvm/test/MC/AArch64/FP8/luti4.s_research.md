# Research: sources/llvm-project/llvm/test/MC/AArch64/FP8/luti4.s

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/FP8/luti4.s`
Purpose: positive encoding/disassembly test for vector `luti4`. Important forms cover `.16b` and `.8h` variants, including two-vector halfword tables. Dependencies/integration: `llvm-mc`, `llvm-objdump`, `+lut`. Risks/study notes: compare with `luti2.s` to see how the opcode changes for 2-entry vs 4-entry lookup semantics.
