# Research: sources/llvm-project/llvm/lib/Transforms/Utils/LoopUnrollRuntime.cpp

Source group: `group-006692-8fc4e2a609ba`
Grouped report: `Docs/researches/groups/group-006692-8fc4e2a609ba_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/LoopUnrollRuntime.cpp`
- **Purpose:** Generates prolog or epilog remainder code for runtime-trip-count unrolling when trip count is not a known multiple of the unroll factor.
- **Key symbols:** Main entrypoint is `UnrollRuntimeLoopRemainder(...)`. Supporting routines are `ConnectProlog()`, `ConnectEpilog()`, `CloneLoopBlocks()`, `CreateTripRemainder()`, `probOfNextInRemainder()`, and `canProfitablyRuntimeUnrollMultiExitLoop()`.
- **Configuration/statistics:** `DEBUG_TYPE "loop-unroll"`, `NumRuntimeUnrolled`, and flags `unroll-runtime-multi-exit` plus `unroll-runtime-other-exit-predictable`. Static weight tables `UnrolledLoopHeaderWeights` and `EpilogHeaderWeights` guide guard probabilities when precise profile reasoning is unavailable.
- **Dependencies:** Relies on `LoopInfo`, `DominatorTree`, `ScalarEvolution` and `SCEVExpander`, `AssumptionCache`, profile metadata helpers, block splitting/cloning/local CFG utilities, and optional `TargetTransformInfo` for profitability/expansion cost.
- **Integration role:** This file is the runtime counterpart to `LoopUnroll.cpp`; the latter delegates here when `ULO.Runtime` is enabled. It preserves loop analyses as much as possible and can optionally recursively unroll the generated remainder loop.
- **Notable mechanics:** It computes runtime `TripCount` and `ModVal`, creates guard branches, clones the original loop into a remainder loop, rewrites PHIs for loop header and exits, and either attaches a prolog before the original loop or an epilog after it. It handles latch-exit and some multi-exit cases, with LCSSA-preservation requirements.
- **Profile handling:** It derives refined probabilities for remainder-loop guards/latches from the original loop probability when available, instead of relying only on fixed branch weights. That logic is local and carefully documented.
- **Risks/study notes:** Correctness is delicate around poison/undef trip counts, overflow in `BECount + 1`, multi-exit loops, and CFG/PHI repair across split exits. The code explicitly freezes trip counts when needed, has hard simplify-form prerequisites, and uses several bailout conditions for non-computable or too-expensive SCEV expansions.
