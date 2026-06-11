# Research: sources/llvm-project/llvm/test/MC/ARM/thumb-8-bit-relocs.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/thumb-8-bit-relocs.s`
Thumb literal/ALU relocation test for split 8-bit symbol fragments `:upper8_15:`, `:upper0_7:`, `:lower8_15:`, and `:lower0_7:`. It verifies textual preservation and relocation kinds `R_ARM_THM_ALU_ABS_G3/G2_NC/G1_NC/G0_NC`. Integration role is narrow but foundational for Thumb multi-fragment constant materialization.
