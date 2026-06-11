# Research: sources/llvm-project/llvm/test/MC/Hexagon/branch-relax-far.s

Source group: `group-006914-abe8b983eb1b`
Grouped report: `Docs/researches/groups/group-006914-abe8b983eb1b_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/branch-relax-far.s`
Purpose: tests relaxation of short conditional branches to extended forms when the target is far away. Integration role is backend fixup/relaxation, with risk around missing `immext` insertion for B15/B13-style branches.
