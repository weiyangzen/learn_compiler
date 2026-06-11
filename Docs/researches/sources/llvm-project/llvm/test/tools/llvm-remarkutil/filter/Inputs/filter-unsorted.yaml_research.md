# Research: sources/llvm-project/llvm/test/tools/llvm-remarkutil/filter/Inputs/filter-unsorted.yaml

Source group: `group-007189-970d38f22013`
Grouped report: `Docs/researches/groups/group-007189-970d38f22013_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-remarkutil/filter/Inputs/filter-unsorted.yaml`
Purpose: Unsorted remark stream for filter tests that should not rely on input ordering.

Important symbols/configuration: Documents appear in order `Analysis`, `Passed`, `Missed` with different passes/functions/debug locations.

Dependencies: LLVM remark YAML schema.

Integration role: Verifies filter output correctness when source remarks are not pre-sorted.

Risks: Tools assuming stable sorted input may mis-handle this case.

Study notes: Compare directly against `filter.yaml`; content is similar but reordered.
