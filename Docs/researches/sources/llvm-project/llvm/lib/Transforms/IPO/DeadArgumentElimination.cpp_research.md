# Research: sources/llvm-project/llvm/lib/Transforms/IPO/DeadArgumentElimination.cpp

Source group: `group-006645-7805dfa68b0a`
Grouped report: `Docs/researches/groups/group-006645-7805dfa68b0a_research.md`

## `sources/llvm-project/llvm/lib/Transforms/IPO/DeadArgumentElimination.cpp`
- Purpose: removes unused function parameters and return-value components, optionally strips dead varargs, and can poison unused call operands when signature changes are unsafe.
- Important symbols/configuration: legacy wrappers `DAE` and bugpoint-only `DAH`; statistics for eliminated args/returns and poison replacements; key routines `deleteDeadVarargs`, `surveyFunction`, `markValue/markLive/propagateLiveness`, `removeDeadStuffFromFunction`, `removeDeadArgumentsFromCallers`.
- Dependencies/integration: mixes legacy and new PM APIs; depends on IR cloning/splicing, attribute rewriting, `OptimizationRemarkEmitter`, `SplitEdge` for invoke result materialization, and debug metadata updates including `DISubprogram::cloneWithCC(DW_CC_nocall)`.
- Risks/study notes: behavior is heavily constrained by ABI/calling-convention correctness: musttail, naked, inalloca/preallocated, varargs, exact-definition checks, and metadata-only uses all affect transform legality. There is a suspicious condition in `markFnOrRetTyFrozenOnMusttail()` using `!= SwiftTail || != Tail`, which effectively always freezes the whole function; worth reviewing closely.
