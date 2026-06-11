# Research: sources/llvm-project/llvm/test/tools/llvm-remarkutil/Inputs/two-remarks.yaml

Source group: `group-007189-970d38f22013`
Grouped report: `Docs/researches/groups/group-007189-970d38f22013_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-remarkutil/Inputs/two-remarks.yaml`
Purpose: Small mixed-remark fixture combining stack-size and instruction-count remarks for one function.

Important symbols/configuration: `prologepilog/StackSize` and `asm-printer/InstructionCount` both on `func0`.

Dependencies: LLVM remark YAML schema.

Integration role: Likely input for summary/diff utilities that correlate multiple remark types per function.

Risks: Correlation depends on matching `Function`, not document order alone.

Study notes: This is the smallest realistic “paired metrics” input.
