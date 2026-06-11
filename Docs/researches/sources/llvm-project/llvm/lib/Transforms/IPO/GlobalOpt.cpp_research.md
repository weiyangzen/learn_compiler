# Research: sources/llvm-project/llvm/lib/Transforms/IPO/GlobalOpt.cpp

Source group: `group-006647-40338ab1c37f`
Grouped report: `Docs/researches/groups/group-006647-40338ab1c37f_research.md`

## `sources/llvm-project/llvm/lib/Transforms/IPO/GlobalOpt.cpp`
- Purpose: implements the main IPO global-optimization pass over an LLVM `Module`, combining global-variable simplification, dead global/function cleanup, alias/ifunc cleanup, ctor evaluation, and some calling-convention/attribute rewrites. The central fixed-point driver is `optimizeGlobalsInModule`, and the new-PM entrypoint is `GlobalOptPass::run`.
- Important symbols/configuration:
  - Statistics track each transform class: `NumMarked`, `NumSRA`, `NumDeleted`, `NumGlobUses`, `NumFastCallFns`, `NumColdCC`, `NumIFuncsResolved`, etc.
  - Hidden flags gate behavior: `optimize-non-fmv-callers`, `max-ifunc-versions`, `enable-coldcc-stress-test`, `coldcc-rel-freq`.
  - Core global rewrites live in helpers such as `CleanupConstantGlobalUsers`, `CleanupPointerRootUsers`, `SRAGlobal`, `TryToShrinkGlobalToBoolean`, `OptimizeGlobalAddressOfAllocation`, and `processInternalGlobal`.
- Dependencies and analyses:
  - Heavy use of IR utilities and analyses: `TargetLibraryInfo`, `TargetTransformInfo`, `DominatorTree`, `BlockFrequencyInfo`, `ConstantFold*`, `MemoryBuiltins`, `Evaluator`, `GlobalStatus`, ctor utilities, debug metadata APIs.
  - Pass-manager integration is explicit: `GlobalOptPass::run` fetches function analyses via `FunctionAnalysisManagerModuleProxy`, invalidates CFG analyses only when unreachable blocks are removed, and clears deleted-function analyses via `DeleteFnCallback`.
- Integration role:
  - This is the broad “cleanup and canonicalization” IPO pass for globals and local-linkage functions.
  - It rewrites IR so later passes see simpler forms: constants instead of loads, scalars instead of aggregate globals, direct callees instead of aliases/ifuncs, and localized allocas instead of single-function globals.
  - It also opportunistically adjusts ABI-relevant properties: `fastcc`, `coldcc`, removal of `nest`, `inalloca`, and `preallocated` when proven safe.
- Risks / correctness constraints visible in code:
  - Many transforms are guarded by precise structural checks: local linkage, no address-taken, atomic-ordering restrictions, dominance checks, single-store patterns, address-space capability checks, and comdat survivability.
  - Several routines intentionally bail on unknown users or non-constant offsets/types; the pass is conservative rather than exhaustive.
  - Debug info is partially preserved (`transferSRADebugInfo`, `SalvageDebugInfo`), but comments and fallback paths show this is delicate, especially for SRA and bool shrinking.
  - The fixed-point loop means transforms can unlock each other; analysis invalidation has to stay correct or stale data would be dangerous.
- Study notes:
  - Good reading order: `processGlobal` -> `processInternalGlobal` -> `optimizeGlobalsInModule`.
  - The file naturally splits into themes: dead/store-only globals, constant/global SRA, once-stored pointer globals, function attribute/CC cleanup, alias handling, ctor/dtor handling, then ifunc resolution.
  - The pass is a good map of LLVM’s “prove enough, then rewrite aggressively” IPO style: lots of local reasoning, strong bailout conditions, iterative convergence.
