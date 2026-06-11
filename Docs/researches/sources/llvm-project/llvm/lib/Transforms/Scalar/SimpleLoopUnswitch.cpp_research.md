# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/SimpleLoopUnswitch.cpp

Source group: `group-006685-b3b2c609d841`
Grouped report: `Docs/researches/groups/group-006685-b3b2c609d841_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/SimpleLoopUnswitch.cpp`
- Purpose: implements `SimpleLoopUnswitchPass`, hoisting loop-invariant control flow out of loops. It handles both trivial unswitching (no loop cloning) and non-trivial unswitching (clone/rebuild loop regions when profitable).
- Important symbols/config:
  - CLI knobs: `enable-nontrivial-unswitch`, `unswitch-threshold`, `enable-unswitch-cost-multiplier`, `simple-loop-unswitch-guards`, `freeze-loop-unswitch-cond`, `simple-loop-unswitch-inject-invariant-conditions`, `simple-loop-unswitch-memoryssa-threshold`.
  - Core structs: `NonTrivialUnswitchCandidate`, `InjectedInvariant`, `CompareDesc`.
  - Main entrypoints: `unswitchLoop`, `unswitchAllTrivialConditions`, `unswitchBestCondition`, `unswitchNontrivialInvariants`, `SimpleLoopUnswitchPass::run`.
  - Stats: `NumBranches`, `NumSwitches`, `NumTrivial`, `NumSelects`, `NumGuards`, `NumInvariantConditionsInjected`.
- Dependencies: heavily coupled to `LoopInfo`, `DominatorTree`, `MemorySSAUpdater`, `ScalarEvolution`, `AssumptionCache`, `TargetTransformInfo`, LCSSA/dedicated-exit utilities, CFG split/clone helpers, and profile metadata utilities.
- Integration role:
  - Trivial path rewrites invariant branches/switches by splitting preheaders/exits and updating PHIs.
  - Non-trivial path collects invariant/select/guard/partial-IV candidates, cost-models them, optionally injects new invariant checks, clones only needed loop regions, rebuilds `LoopInfo`, repairs LCSSA/dedicated exits, and revisits or deletes loops through `LPMUpdater`.
  - Explicitly expects prior CFG cleanup; comments repeatedly defer dead-branch folding and final cleanup to `simplifycfg`.
- Risks:
  - High correctness surface: CFG edits must keep `DT`, `LI`, `MSSA`, LCSSA, exit blocks, and loop parentage in sync.
  - Poison/undef handling is subtle; `freeze` insertion is used to avoid hoisting UB.
  - Metadata semantics matter: branch weights, `make.implicit`, loop attributes disabling repeated partial/injected unswitch.
  - Non-trivial unswitching is blocked for unsafe-to-clone loops, convergent calls, token-typed cross-block uses, irreducible CFG, and some EH exits.
- Study notes:
  - Read top-down as: candidate discovery -> cost selection -> transform -> loop/analysis repair.
  - The hardest code is loop cloning/reconstruction: `buildClonedLoopBlocks`, `buildClonedLoops`, `rebuildLoopAfterUnswitch`, `postUnswitch`.
  - Partial unswitching and invariant-injection are specialized extensions beyond classic “full invariant branch hoist”.
