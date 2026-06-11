# Research: sources/llvm-project/llvm/test/TableGen/RegisterByHwMode.td

Source group: `group-006991-68423cbea2bd`
Grouped report: `Docs/researches/groups/group-006991-68423cbea2bd_research.md`

## `sources/llvm-project/llvm/test/TableGen/RegisterByHwMode.td`
Purpose: broad cross-generator test for `RegisterByHwMode`. Important symbols are `ModeCountReg`, `NullReg`, `PtrRegFor64BitModesOnly`, `EvenPtrRC`, aliases, pseudo expansions, and helper namespace `MyTarget::RegisterByHwMode`; dependencies include `Common/RegisterByHwModeCommon.td`, subtarget/instrinfo/asm matcher/pseudo-lowering/asm writer/register-info generators. Integration role: verifies generated accessor functions, hw-mode bitset computation, regclass-by-mode tables, alias predicate validation, matcher conversions that materialize mode-specific physical regs, and pseudo lowering that injects those regs at MC lowering time. Risk/study note: the comments explicitly note no DAGISel/GlobalISel support yet, so scope is intentionally limited.
