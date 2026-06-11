# Research: sources/llvm-project/llvm/test/tools/llvm-remarkutil/size-diff/Inputs/2-identical-func-1-instr-1-stack.yaml

Source group: `group-007189-970d38f22013`
Grouped report: `Docs/researches/groups/group-007189-970d38f22013_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-remarkutil/size-diff/Inputs/2-identical-func-1-instr-1-stack.yaml`
Purpose: Size-diff fixture with two identical functions.

Important symbols/configuration: `func0` and `func1` both carry stack `1` and instruction `1`.

Dependencies: LLVM remark YAML schema.

Integration role: Tests per-function aggregation and handling of multiple unchanged entries.

Risks: Deduplication logic must not merge distinct functions with identical metrics.

Study notes: Identity is by function name, not by metric tuple.
