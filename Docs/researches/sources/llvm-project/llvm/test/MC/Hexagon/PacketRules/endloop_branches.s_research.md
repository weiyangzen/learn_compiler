# Research: sources/llvm-project/llvm/test/MC/Hexagon/PacketRules/endloop_branches.s

Source group: `group-006914-abe8b983eb1b`
Grouped report: `Docs/researches/groups/group-006914-abe8b983eb1b_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/PacketRules/endloop_branches.s`
Purpose: rejects mixing branch-like instructions with `:endloop0/1` hardware loop packets. It covers jump, call, and `dealloc_return`, guarding loop packet semantics.
