# Research: sources/llvm-project/llvm/test/tools/llvm-remarkutil/count/Inputs/remark-filter-by.yaml

Source group: `group-007189-970d38f22013`
Grouped report: `Docs/researches/groups/group-007189-970d38f22013_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-remarkutil/count/Inputs/remark-filter-by.yaml`
Purpose: Fixture for filtering counts by remark kind/pass/name.

Important symbols/configuration: Mixed remark kinds `!Analysis`, `!Missed`, `!Passed`; two passes `generic-remarks-pass` and `generic-remarks-pass2`; varying arg counts.

Dependencies: LLVM remark YAML schema.

Integration role: Tests that filtering respects remark type and pass, not just shared fields like function.

Risks: Superficially similar records can be separated only by tag or pass name.

Study notes: Good input for verifying multi-predicate filters.
