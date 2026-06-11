# Research: sources/llvm-project/llvm/test/TableGen/RegClassByHwModeAlias.td

Source group: `group-006991-68423cbea2bd`
Grouped report: `Docs/researches/groups/group-006991-68423cbea2bd_research.md`

## `sources/llvm-project/llvm/test/TableGen/RegClassByHwModeAlias.td`
Purpose: tests asm-writer alias predicates involving `RegClassByHwMode` and `RegisterByHwMode`. Important symbols are `PtrRC`, `EvenPtrRC`, `NullReg`, `TEST_XREG`, `TEST_PTR`, and aliases `MY_T_*`; dependency is `RegClassByHwModeCommon.td` plus asm writer with subtarget access. Integration role: verifies alias conditions use `K_RegClassByHwMode` and generated custom predicate helpers for `NullReg`. Risk/study note: narrower than the full cross-generator test; focused on pretty-printing/alias validation.
