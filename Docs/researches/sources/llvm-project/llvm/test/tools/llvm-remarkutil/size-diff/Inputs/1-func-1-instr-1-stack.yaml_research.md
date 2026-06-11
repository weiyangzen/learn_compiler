# Research: sources/llvm-project/llvm/test/tools/llvm-remarkutil/size-diff/Inputs/1-func-1-instr-1-stack.yaml

Source group: `group-007189-970d38f22013`
Grouped report: `Docs/researches/groups/group-007189-970d38f22013_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-remarkutil/size-diff/Inputs/1-func-1-instr-1-stack.yaml`
Purpose: Baseline size-diff input with one function and matched instruction/stack metrics.

Important symbols/configuration: `func0` has `NumStackBytes: '1'` and `NumInstructions: '1'`.

Dependencies: LLVM remark YAML schema.

Integration role: Reference side of size-diff comparisons.

Risks: None beyond string-to-int parsing.

Study notes: Smallest non-empty valid size-diff input.
