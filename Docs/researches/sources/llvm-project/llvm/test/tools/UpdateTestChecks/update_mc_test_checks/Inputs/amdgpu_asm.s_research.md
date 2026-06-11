# Research: sources/llvm-project/llvm/test/tools/UpdateTestChecks/update_mc_test_checks/Inputs/amdgpu_asm.s

Source group: `group-006994-029c6c52739a`
Grouped report: `Docs/researches/groups/group-006994-029c6c52739a_research.md`

## `sources/llvm-project/llvm/test/tools/UpdateTestChecks/update_mc_test_checks/Inputs/amdgpu_asm.s`
Purpose: basic AMDGPU assembly input for MC updater tests. Important content: `RUN:` invokes `llvm-mc -show-encoding`; body includes `v_bfrev_b32` and `ds_swizzle_b32 ... swizzle(BITMASK_PERM, "01pip")`. Integration: covers ordinary encoding output and a more exotic operand syntax. Risks/study notes: the swizzle syntax is likely the parsing stress point.
