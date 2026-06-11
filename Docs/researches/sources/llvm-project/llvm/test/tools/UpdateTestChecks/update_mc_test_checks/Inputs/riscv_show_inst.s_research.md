# Research: sources/llvm-project/llvm/test/tools/UpdateTestChecks/update_mc_test_checks/Inputs/riscv_show_inst.s

Source group: `group-006994-029c6c52739a`
Grouped report: `Docs/researches/groups/group-006994-029c6c52739a_research.md`

## `sources/llvm-project/llvm/test/tools/UpdateTestChecks/update_mc_test_checks/Inputs/riscv_show_inst.s`
Purpose: RISC-V MC updater fixture using `-show-inst`. Important content: one `add a0, a1, a2` under `llvm-mc -triple=riscv32 -mattr=+experimental-y -show-encoding -show-inst`. Integration: ensures updater handles both encoding and printed-inst output. Risks/study notes: relies on an experimental feature flag.
