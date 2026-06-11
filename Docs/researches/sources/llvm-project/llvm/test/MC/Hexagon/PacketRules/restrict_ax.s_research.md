# Research: sources/llvm-project/llvm/test/MC/Hexagon/PacketRules/restrict_ax.s

Source group: `group-006914-abe8b983eb1b`
Grouped report: `Docs/researches/groups/group-006914-abe8b983eb1b_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/PacketRules/restrict_ax.s`
Purpose: packet-rule regression that `memw_locked` may only pair with allowed instruction classes. It ensures slot/type restrictions are enforced for mixed memory/FPU packets.
