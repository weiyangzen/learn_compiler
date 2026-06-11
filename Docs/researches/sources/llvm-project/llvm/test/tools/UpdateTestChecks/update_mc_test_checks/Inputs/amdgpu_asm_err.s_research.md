# Research: sources/llvm-project/llvm/test/tools/UpdateTestChecks/update_mc_test_checks/Inputs/amdgpu_asm_err.s

Source group: `group-006994-029c6c52739a`
Grouped report: `Docs/researches/groups/group-006994-029c6c52739a_research.md`

## `sources/llvm-project/llvm/test/tools/UpdateTestChecks/update_mc_test_checks/Inputs/amdgpu_asm_err.s`
Purpose: AMDGPU MC updater error-path fixture. Important content: two `RUN:` lines use `not llvm-mc` with different flags; first instruction is invalid (`v299`), second is valid. Integration: checks that updater handles diagnostics and mixed valid/invalid lines correctly. Risks/study notes: ordering matters because the first error should dominate expected output generation.
