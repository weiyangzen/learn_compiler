# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop3_from_vop2_dpp16.s

Source group: `group-006763-4f43ea746067`
Grouped report: `Docs/researches/groups/group-006763-4f43ea746067_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop3_from_vop2_dpp16.s`
Purpose: real-true16 companion to the previous DPP16 test.

Important symbols/configuration: same DPP16 control coverage, but `f16` cases include `.l`/`.h` spelling and `op_sel`-driven canonical output.

Dependencies/integration: ensures DPP16 and true16 half-lane selection compose correctly in the assembler/printer.

Risks/study notes: this is the main file for studying the interaction between DPP16 control words and half-lane operand selection on VOP3 E64 instructions.
