# Research: sources/llvm-project/llvm/lib/Transforms/IPO/Inliner.cpp

Source group: `group-006648-39973d51f6db`
Grouped report: `Docs/researches/groups/group-006648-39973d51f6db_research.md`

## `sources/llvm-project/llvm/lib/Transforms/IPO/Inliner.cpp`
- Purpose: provides the common CGSCC inlining engine mechanics. Profitability is delegated to `InlineAdvisor`; this file manages traversal, worklists, SCC updates, cleanup, and analysis invalidation.
- Important symbols/config: `IntraSCCCostMultiplier`, `InlinerForwardingScanLimit`, advisor-printing flags, and the `cgscc-inline-replay-*` options for remark-driven replay via `ReplayInlineAdvisor`.
- `InlinerPass::run()` builds an SCC-local call worklist, requests `InlineAdvice`, executes `InlineFunction`, appends newly exposed callsites, tries devirtualization on fresh indirect calls, and eagerly drops dead callees with `makeFunctionBodyUnreachable()`.
- The SCC management logic is central: it uses `LazyCallGraph`, `CGSCCUpdateResult`, `updateCGAndAnalysisManagerForCGSCCPass()`, and `UR.InlinedInternalEdges` to avoid infinite inlining through SCC split/merge cycles.
- Dependencies: `InlineAdvisor`/`DefaultInlineAdvisor`, `ReplayInlineAdvisor`, `BlockFrequencyAnalysis`, `AssumptionAnalysis`, `AAManager`, `OptimizationRemarkEmitterAnalysis`, and devirtualization helpers like `tryPromoteCall()`.
- `ModuleInlinerWrapperPass` owns pipeline composition: optional mandatory-only pass first, repeated devirtualization wrapper, then after-CGSCC module passes. It also creates/discards `InlineAdvisorAnalysis`.
- Risks/study notes: mutation and invalidation are the hard parts, not the actual inline decision. Watch the `Calls` vector semantics, dead-function handling for comdats, and the distinction between in-SCC and cross-SCC growth control via cost multipliers.
