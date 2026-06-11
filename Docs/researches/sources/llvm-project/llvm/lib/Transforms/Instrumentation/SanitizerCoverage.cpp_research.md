# Research: sources/llvm-project/llvm/lib/Transforms/Instrumentation/SanitizerCoverage.cpp

Source group: `group-006669-9889db2975eb`
Grouped report: `Docs/researches/groups/group-006669-9889db2975eb_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Instrumentation/SanitizerCoverage.cpp`
- Purpose: module-level IR instrumentation pass for sanitizer coverage; adds per-block/edge hooks, compare/div/gep/load/store tracing, optional PC/control-flow tables, and runtime init ctors.
- Important symbols/config: many `cl::opt` flags feed `OverrideFromCL`; `ModuleSanitizerCoverage` owns callback declarations, per-function section arrays, gating state, and target-specific section naming; `instrumentModule` is the top-level driver.
- Dependencies/integration: relies on dominator/postdominator analyses for block pruning, `SpecialCaseList` allow/block filtering, `ModuleUtils` for ctors/used lists, and target triple/data layout for ABI/section details; inserts runtime calls like `__sanitizer_cov_*`.
- Risks/study notes: behavior is highly target-format-sensitive (`COFF`/`MachO`/ELF start-stop symbols, COMDAT, constructor retention); pruning logic intentionally skips unreachable/catchswitch/full-dominator blocks; gated callbacks only support `trace-pc-guard`/`trace-cmp`; stack-depth mode mixes TLS globals, frameaddress intrinsic, and callback-threshold heuristics.
