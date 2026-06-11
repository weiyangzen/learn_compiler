# Research: sources/llvm-project/llvm/test/tools/UpdateTestChecks/update_mc_test_checks/Inputs/amdgpu_asm_sort_with_comment.s

Source group: `group-006994-029c6c52739a`
Grouped report: `Docs/researches/groups/group-006994-029c6c52739a_research.md`

## `sources/llvm-project/llvm/test/tools/UpdateTestChecks/update_mc_test_checks/Inputs/amdgpu_asm_sort_with_comment.s`
Purpose: comment-preservation/sorting fixture for MC updater tests. Important content: repeated instructions interleaved with inline and standalone comments A/B/C. Integration: checks that sorting/dedup logic does not lose or misassociate comments. Risks/study notes: comment placement is the real test surface.
