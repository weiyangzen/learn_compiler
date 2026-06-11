# Research: sources/llvm-project/llvm/lib/Transforms/IPO/ModuleInliner.cpp

Source group: `group-006650-be9f9b3c31ac`
Grouped report: `Docs/researches/groups/group-006650-be9f9b3c31ac_research.md`

## `sources/llvm-project/llvm/lib/Transforms/IPO/ModuleInliner.cpp`
Purpose: implements module-wide inlining mechanics using a global priority worklist of call sites, rather than SCC/call-graph-local traversal. Profitability is delegated to `InlineAdvisor`; this file orchestrates discovery, scheduling, execution, and cleanup.

Important symbols/configuration:
- `ModuleInlinerPass::run`: main pass driver.
- `getAdvisor`: obtains an `InlineAdvisor` from `InlineAdvisorAnalysis`, or falls back to an owned `DefaultInlineAdvisor` for standalone/test usage.
- `CtxProfPromoteAlwaysInline`: hidden option enabling contextual-profile-guided indirect call promotion when specialized modules contain `alwaysinline` targets.
- Stats: `NumInlined`, `NumDeleted`.

Dependencies and integration:
- Analysis dependencies are broad and explicit:
  - `InlineAdvisorAnalysis`, `CtxProfAnalysis`, optional `ProfileSummaryAnalysis`.
  - Per-function analyses from `FAM`: `TargetLibraryInfo`, `OptimizationRemarkEmitter`, `AssumptionCache`, `BlockFrequencyAnalysis`, `AAManager`.
- Uses `getInlineOrder(...)` to obtain a module-global priority queue abstraction.
- Calls `InlineFunction(...)` with:
  - attribute merging enabled,
  - AA from the caller,
  - lifetime insertion,
  - inline history tracking,
  - contextual profile info.
- Integrates with optimization remarks: when a direct callee is declaration-only and not an intrinsic, it emits a missed-inline remark.

Behavioral notes:
- Initial worklist population scans every non-declaration function instruction-by-instruction:
  - direct calls to defined callees are queued immediately;
  - direct calls to declarations emit “unavailable definition” remarks;
  - indirect calls may be promoted first under contextual-profile mode.
- Main loop:
  - pops highest-priority `CallBase`,
  - asks the advisor for per-call advice,
  - attempts inlining only when recommended,
  - pushes newly exposed inlined call sites back onto the same global queue.
- Post-inline, it opportunistically tries devirtualization-style promotion on newly created indirect calls via `tryPromoteCall` when in a specialized contextual-profile module.
- Local callees with no remaining uses and not recognized as known library functions are eagerly tombstoned:
  - remove dead constant users,
  - erase pending queued calls whose caller is the dead callee,
  - `dropAllReferences`,
  - defer actual function deletion until the end.
- Final cleanup clears cached analyses for dead functions before erasing them from the module.

Risks:
- The file explicitly notes significant duplication with the SCC inliner, so behavioral drift between the two implementations is a maintenance risk.
- Priority-queue behavior depends on `InlineOrder`; determinism and profitability are partly external to this file.
- Dead-function deletion is intentionally deferred, so intermediate states contain body-less functions whose addresses remain valid; any misuse after `dropAllReferences()` would be a bug.
- `isKnownLibFunction` relies on `TargetLibraryInfo` and vector-library knowledge; misclassification could incorrectly delete a local helper that should remain callable through non-obvious means.
- Indirect call promotion is only partially integrated: one path is ctx-prof-specific during initial discovery, another is opportunistic after inlining, and a comment notes missing enablement for ctxprof in one branch.

Study notes:
- This file is the orchestration layer, not the cost model. For full understanding, pair it with `InlineAdvisor`, `InlineOrder`, and `InlineFunction`.
- The key design difference from SCC inlining is global scheduling: call sites compete module-wide instead of being constrained by bottom-up SCC traversal.
- The most important lifecycle to trace is: discover callsites -> advisor decision -> inline -> enqueue new sites -> eagerly mark trivially dead locals -> final deletion.
