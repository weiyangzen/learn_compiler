# Research: sources/llvm-project/llvm/test/tools/llvm-remarkutil/count/Inputs/remark-group-by.yaml

Source group: `group-007189-970d38f22013`
Grouped report: `Docs/researches/groups/group-007189-970d38f22013_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-remarkutil/count/Inputs/remark-group-by.yaml`
Purpose: Fixture for group-by behavior across remark type, pass, file, and function.

Important symbols/configuration: Six remarks spanning `!Analysis`, `!Missed`, `!Passed`, four pass names, three functions, and three source files; each has a `count` arg.

Dependencies: LLVM remark YAML schema.

Integration role: Exercises complex grouping/cross-tab logic in `llvm-remarkutil count`.

Risks: Same `Name: Remark` everywhere means grouping bugs may collapse too aggressively if pass/type/function/file are ignored.

Study notes: Use it to see which fields are truly part of the grouping key.
