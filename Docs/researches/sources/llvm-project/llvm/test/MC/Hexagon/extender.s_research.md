# Research: sources/llvm-project/llvm/test/MC/Hexagon/extender.s

Source group: `group-006914-abe8b983eb1b`
Grouped report: `Docs/researches/groups/group-006914-abe8b983eb1b_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/extender.s`
Purpose: broad coverage for `immext` insertion and GP-relative vs absolute addressing across many load/store forms and new-value stores. Integration role is immediate-range lowering and instruction selection; study note is the repeated contrast between `##1024056` and `GP + #56`.
