# Research: sources/llvm-project/llvm/test/MC/Hexagon/PacketRules/hvx_vshuff_vdeal.s

Source group: `group-006914-abe8b983eb1b`
Grouped report: `Docs/researches/groups/group-006914-abe8b983eb1b_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/PacketRules/hvx_vshuff_vdeal.s`
Purpose: ensures HVX packet checking catches double modification when `vshuff`/`vdeal` implicitly write a source register already written in the packet. This is a register-def hazard regression.
