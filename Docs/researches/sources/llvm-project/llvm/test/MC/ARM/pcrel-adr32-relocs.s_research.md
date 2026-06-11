# Research: sources/llvm-project/llvm/test/MC/ARM/pcrel-adr32-relocs.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/pcrel-adr32-relocs.s`
ARM/Thumb mixed relocation test for 32-bit `adr`, checking `R_ARM_ALU_PC_G0` in ARM mode and `R_ARM_THM_ALU_PREL_11_0` in Thumb. It also runs big-endian triples to ensure relocation/disassembly behavior is endian-stable. This file is central for PC-relative ALU relocation plumbing and addend reconstruction across instruction sets.
