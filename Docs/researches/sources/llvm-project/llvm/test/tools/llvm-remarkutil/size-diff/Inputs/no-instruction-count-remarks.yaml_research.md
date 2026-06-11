# Research: sources/llvm-project/llvm/test/tools/llvm-remarkutil/size-diff/Inputs/no-instruction-count-remarks.yaml

Source group: `group-007189-970d38f22013`
Grouped report: `Docs/researches/groups/group-007189-970d38f22013_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-remarkutil/size-diff/Inputs/no-instruction-count-remarks.yaml`
Purpose: Negative/incomplete schema test.

Important symbols/configuration: Contains only `StackSize` for `func0`, no `InstructionCount`.

Dependencies: LLVM remark YAML schema.

Integration role: Tests behavior when required paired metric data is absent.

Risks: Code assuming both remark types per function may misreport or crash.

Study notes: Useful for validating explicit “missing metric” diagnostics.
