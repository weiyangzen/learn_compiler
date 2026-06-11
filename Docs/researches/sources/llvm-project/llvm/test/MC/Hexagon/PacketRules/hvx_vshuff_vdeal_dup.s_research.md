# Research: sources/llvm-project/llvm/test/MC/Hexagon/PacketRules/hvx_vshuff_vdeal_dup.s

Source group: `group-006914-abe8b983eb1b`
Grouped report: `Docs/researches/groups/group-006914-abe8b983eb1b_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/PacketRules/hvx_vshuff_vdeal_dup.s`
Purpose: similar hazard test for self-referential `vshuff(v0,v0,...)` and `vdeal(v1,v1,...)`. It protects implicit-def modeling for these instructions.
