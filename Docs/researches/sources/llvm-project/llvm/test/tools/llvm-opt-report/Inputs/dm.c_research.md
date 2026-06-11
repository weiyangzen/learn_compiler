# Research: sources/llvm-project/llvm/test/tools/llvm-opt-report/Inputs/dm.c

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-opt-report/Inputs/dm.c`
Purpose: small C source for optimization-report fixtures: `foo` conditionally calls external `bar` or loops forever; `quack` and `quack2` call `foo` with constants. Important control-flow shape is the infinite loop in the `else` branch. Integration role is as input semantics for inline/vectorize remark YAML; risk is edits invalidating remark coordinates.
