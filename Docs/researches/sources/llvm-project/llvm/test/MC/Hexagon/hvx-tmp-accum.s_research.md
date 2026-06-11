# Research: sources/llvm-project/llvm/test/MC/Hexagon/hvx-tmp-accum.s

Source group: `group-006914-abe8b983eb1b`
Grouped report: `Docs/researches/groups/group-006914-abe8b983eb1b_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/hvx-tmp-accum.s`
Purpose: rejects packets that accumulate into the same vector register marked `.tmp` in the packet. It protects a subtle HVX temporary-register hazard rule.
