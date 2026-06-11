# Research: sources/llvm-project/llvm/test/tools/UpdateTestChecks/update_llc_test_checks/Inputs/amdgpu_function_alt.s

Source group: `group-006994-029c6c52739a`
Grouped report: `Docs/researches/groups/group-006994-029c6c52739a_research.md`

## `sources/llvm-project/llvm/test/tools/UpdateTestChecks/update_llc_test_checks/Inputs/amdgpu_function_alt.s`
Purpose: AMDGPU assembly input for `update_llc_test_checks.py` tests. Important content: PAL-targeted function `sample` with metadata sections (`.amdgcn_target`, `.amd_amdgpu_isa`, YAML-like `.amdgpu_pal_metadata`) and a simple instruction body. Dependencies/integration: used to verify the updater handles alternative AMDGPU function/metadata layouts. Risks/study notes: metadata formatting is part of the test surface, not incidental text.
