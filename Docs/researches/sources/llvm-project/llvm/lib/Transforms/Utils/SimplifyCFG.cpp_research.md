# Research: sources/llvm-project/llvm/lib/Transforms/Utils/SimplifyCFG.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/lib/Transforms/Utils/SimplifyCFG.cpp`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Transforms/Utils/SimplifyCFG.cpp/chunk-324b402aee08-00001-of-00002_research.md` |
| 2 | 262144-353979 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Transforms/Utils/SimplifyCFG.cpp/chunk-324b402aee08-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-324b402aee08-00001-of-00002`

## `sources/llvm-project/llvm/lib/Transforms/Utils/SimplifyCFG.cpp`

**Purpose:** Implements LLVM’s `SimplifyCFG` utility pass logic for peephole CFG simplification: folding branches/switches, threading known conditions, hoisting/sinking common code, simplifying EH cleanup/resume paths, speculating small blocks, and preserving/updating SSA, debug info, profiling metadata, dominator tree, and sometimes MemorySSA.

**Important symbols/configuration:**
- `SimplifyCFGOpt`: main optimization helper, parameterized by `TargetTransformInfo`, `DomTreeUpdater`, `DataLayout`, loop headers, and `SimplifyCFGOptions`.
- Hidden `cl::opt`s tune behavior: PHI folding thresholds, common-code hoisting/sinking, conditional faulting load/store hoisting, conditional store merging, branch folding thresholds, speculation limits, invoke merging, switch-to-select limits.
- `STATISTIC`s track switch table/bitmap conversions, branch/value folding, hoist/sink counts, speculation, and invoke simplification/merging.
- Key helpers visible here include:
  - value-comparison folding: `isValueEqualityComparison`, `getValueEqualityComparisonCases`, `foldValueComparisonIntoPredecessors`
  - branch folding/threading: `foldBranchToCommonDest`, `foldCondBranchOnValueKnownInPredecessor`, `SimplifyCondBranchToCondBranch`
  - PHI/select conversion: `foldTwoEntryPHINode`, `validateAndCostRequiredSelects`
  - hoist/sink: `hoistCommonCodeFromSuccessors`, `sinkCommonCodeFromPredecessors`
  - EH cleanup: `simplifyResume`, `simplifySingleResume`, `simplifyCommonResume`, `simplifyCleanupReturn`
  - switch canonicalization: `simplifyBranchOnICmpChain`, `turnSwitchRangeIntoICmp`, `eliminateDeadSwitchCases`, `forwardSwitchConditionToPHI`, partial switch-to-select machinery.

**Dependencies:** This file is tightly coupled to LLVM IR and analysis utilities: `BasicBlock`, terminator instructions, PHI nodes, metadata/debug records, `IRBuilder`, `PatternMatch`, `ConstantRange`, `KnownBits`, `TargetTransformInfo`, `AssumptionCache`, `DomTreeUpdater`, `MemorySSAUpdater`, and utilities from `BasicBlockUtils`, `Local`, `Cloning`, and `ValueMapper`.

**Integration role:** The code rewrites IR in-place while preserving CFG correctness. Many transforms update PHI nodes manually, call `removePredecessor`, split predecessors, clone instructions into predecessors, and apply dominator updates. It also preserves or recomputes branch weights using `ProfDataUtils`, handles debug records carefully, and strips UB-implying metadata when speculating instructions.

**Risks and correctness constraints:**
- CFG rewrites are delicate: every edge insertion/deletion must be mirrored in PHI nodes and `DomTreeUpdater`.
- Speculation is guarded by `isSafeToSpeculativelyExecute`, TTI costs, branch probabilities, and UB/poison checks; missed checks could introduce traps or UB.
- Pointer/int folding avoids unstable pointer representations via `DataLayout`.
- Hoisting/sinking calls rejects `nomerge`, `convergent`, inline asm, incompatible callees, musttail mismatches, token types, EH pads, and unsafe memory reorderings.
- Metadata is actively managed: UB-implying metadata is dropped after speculation; branch weights are scaled/fitted; debug locations and assignment markers require special handling.
- EH transforms must respect landingpad/cleanuppad structure and unwind destinations.

**Study notes:**
- Read this as a collection of local CFG rewrite patterns rather than one algorithm.
- Most transforms follow the same shape: prove structural pattern, prove semantic safety/profitability, update PHIs/metadata/DTU, erase old terminator/block.
- `TargetTransformInfo` is central to profitability, especially speculation, selects, branch folding, and conditional load/store faulting.
- Switch handling is broad: dead case removal, icmp-chain-to-switch, switch-range-to-icmp, switch-result-to-select/lookup-table groundwork.
- The chunk ends mid-`removeSwitchAfterSelectFold`, so later switch cleanup and remaining pass driver logic are not visible here.

### Chunk 2: `chunk-324b402aee08-00002-of-00002`

## `sources/llvm-project/llvm/lib/Transforms/Utils/SimplifyCFG.cpp`

Partial chunk of LLVM’s `SimplifyCFG` implementation focused on switch, branch, duplicate-block, indirect branch, landing pad, and UB-driven CFG simplifications.

**Purpose**

This code rewrites LLVM IR control flow into simpler or more optimizable forms. The visible portion handles switch-to-select/table/arithmetic transforms, switch range reduction, duplicate switch/predecessor arm merging, conditional branch folding, indirect branch cleanup, landing pad merging, and removing edges that would immediately introduce undefined behavior.

**Important Symbols And Logic**

- `trySwitchToSelect()` detects switches that only feed PHIs in a common successor with at most two unique constant results, then replaces the switch with a `select`.
- `SwitchReplacement` models alternatives for switch-result materialization:
  - `SingleValueKind`: all table entries equal.
  - `LinearMapKind`: result is `index * multiplier + offset`.
  - `BitMapKind`: packed integer table loaded by shift/mask.
  - `LookupTableKind`: private constant global array plus indexed load.
- `simplifySwitchLookup()` converts suitable switches feeding PHIs into lookup tables, bitmaps, or arithmetic mappings. It accounts for default handling, holes, masks, branch weights, table density, legal types, `no-jump-tables`, and early-pipeline restrictions.
- `reduceSwitchRange()` rewrites sparse regularly spaced switches into denser switches using subtraction and `llvm.fshl` rotate behavior.
- `simplifySwitchWhenUMin()` simplifies switches over `umin(x, C)` by removing dead cases and possibly replacing unreachable default with the `C` case.
- `simplifySwitchOfPowersOfTwo()` rewrites power-of-two case switches to switch on `cttz(condition)`, with optional `ctpop == 1` guard for reachable defaults.
- `simplifySwitchOfCmpIntrinsic()` folds switches over `ucmp/scmp` intrinsic results into an `icmp` plus conditional branch when destinations permit.
- `EqualBBWrapper`, `mergeIdenticalBBs()`, `simplifyDuplicateSwitchArms()`, and `simplifyDuplicatePredecessors()` identify and merge empty unconditional-branch blocks with equivalent successors and matching successor PHI inputs.
- `simplifyIndirectBr()` removes invalid or duplicate indirect branch destinations, converts zero-destination branches to `unreachable`, one-destination branches to direct branches, and preserves adjusted branch weights.
- `tryToMergeLandingPad()` merges identical empty landing pad blocks that branch to the same successor without needing PHIs.
- `mergeNestedCondBranch()` combines mirrored nested conditional branches into one branch using XOR of conditions.
- `simplifyCondBranch()` orchestrates conditional-branch-specific reductions including value-comparison folding, implied-condition folding, common-destination folding, hoisting, speculative execution, predecessor threading, conditional store merging, and nested branch merging.
- `passingValueIsAlwaysUndefined()` detects whether replacing a PHI/instruction value with null or undef would inevitably cause UB through uses such as load/store/call/div/rem/nonnull/noundef returns.
- `removeUndefIntroducingPredecessor()` removes or redirects predecessors whose incoming PHI values would immediately cause UB.
- `simplifyOnce()` is the main per-basic-block dispatcher for visible simplifications.
- `SimplifyCFGOpt::run()` repeatedly calls `simplifyOnce()` while resimplification is requested.
- Public entry point: `llvm::simplifyCFG(...)`.

**Dependencies And Integration**

This code relies heavily on LLVM IR classes and utilities: `BasicBlock`, `SwitchInst`, `BranchInst`, `PHINode`, `IRBuilder`, `ConstantInt`, `DataLayout`, `TargetTransformInfo`, `DomTreeUpdater`, `DominatorTree`, `AssumptionCache`, intrinsic builders, branch-weight metadata helpers, and CFG utilities such as predecessor/successor iteration.

The transformations integrate with dominance maintenance through `DomTreeUpdater`, profile metadata through branch-weight extraction/fitting, target legality through `TTI` and `DataLayout`, and broader SimplifyCFG pass behavior through `SimplifyCFGOptions`.

**Risks And Subtleties**

- Dominator updates are manually accumulated; missed insert/delete updates can corrupt later analyses.
- Switch lookup-table formation must avoid illegal target types, sparse tables, early-pipeline pessimization, and `no-jump-tables`.
- Poison/undef/default handling is delicate, especially for lookup table holes and linear-map detection.
- Branch-weight preservation is nontrivial when collapsing switches, adding guards, or splitting default probability.
- Several transforms deliberately avoid canonical loop disruption under `NeedCanonicalLoop`.
- UB-based edge removal must prove immediate UB along the same block without intervening control-flow-altering instructions.
- Duplicate block merging depends on successor PHI incoming values; the custom wrapper precomputes PHI maps to avoid compile-time blowups.
- Some transforms are intentionally conservative around EH pads, address-taken blocks, volatile memory, vector GEPs, illegal integer widths, and fuzzing/early optimization modes.

**Study Notes**

This chunk is a good example of LLVM’s CFG simplification style: each local rewrite is guarded by legality, profitability, analysis-preservation, and metadata-maintenance checks. The switch code is especially central: it can lower control flow into arithmetic, bit operations, global lookup tables, selects, or denser switches depending on target costs and IR shape. The final `simplifyOnce()` dispatcher shows the pass ordering: remove dead/unreachable structure first, simplify PHIs and predecessors, then dispatch by terminator kind and request another iteration when a rewrite may enable more cleanup.
