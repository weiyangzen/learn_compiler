# Research: sources/llvm-project/llvm/test/MC/Hexagon/PacketRules/restrict_slot1_aok.s

Source group: `group-006914-abe8b983eb1b`
Grouped report: `Docs/researches/groups/group-006914-abe8b983eb1b_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/PacketRules/restrict_slot1_aok.s`
Purpose: negative slot-combination test for `dczeroa`, which requires an ALU instruction in slot 1. Risk is incorrect slot assignment/shuffling letting illegal packets pass.
