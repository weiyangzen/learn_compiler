# Research: sources/llvm-project/llvm/test/tools/UpdateTestChecks/update_mc_test_checks/Inputs/amdgpu-templates.s

Source group: `group-006994-029c6c52739a`
Grouped report: `Docs/researches/groups/group-006994-029c6c52739a_research.md`

## `sources/llvm-project/llvm/test/tools/UpdateTestChecks/update_mc_test_checks/Inputs/amdgpu-templates.s`
Purpose: assembly template input for `update_mc_test_checks.py`. Important content: explicit `RUN:` with `llvm-mc`, template comment blocks (`INSTS`, `SRC32`, `OPS32`), and one checked instruction `v_bfrev_b32`. Integration: validates that the updater respects templated/commented source layouts while generating checks. Risks/study notes: comments are part of the semantic fixture, not just documentation.
