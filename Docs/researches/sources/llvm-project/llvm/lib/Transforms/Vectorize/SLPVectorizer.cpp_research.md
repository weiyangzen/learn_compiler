# Research: sources/llvm-project/llvm/lib/Transforms/Vectorize/SLPVectorizer.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/lib/Transforms/Vectorize/SLPVectorizer.cpp`
Chunk count: 6

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Transforms/Vectorize/SLPVectorizer.cpp/chunk-66d1acdac281-00001-of-00006_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Transforms/Vectorize/SLPVectorizer.cpp/chunk-66d1acdac281-00002-of-00006_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Transforms/Vectorize/SLPVectorizer.cpp/chunk-66d1acdac281-00003-of-00006_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Transforms/Vectorize/SLPVectorizer.cpp/chunk-66d1acdac281-00004-of-00006_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Transforms/Vectorize/SLPVectorizer.cpp/chunk-66d1acdac281-00005-of-00006_research.md` |
| 6 | 1310720-1350977 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Transforms/Vectorize/SLPVectorizer.cpp/chunk-66d1acdac281-00006-of-00006_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-66d1acdac281-00001-of-00006`

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/SLPVectorizer.cpp`

This chunk is the front half of LLVM’s Bottom-Up SLP vectorizer implementation. It defines pass-level knobs, core utility predicates, tree/vectorization state, operand matching heuristics, and much of the scheduling model used before actual vector emission. The pass groups isomorphic scalar operations, builds a vectorizable tree through use-def chains, estimates profitability, schedules safe bundles, and later emits vector IR.

Important configuration includes many hidden `cl::opt` controls: `vectorize-slp`, `slp-revec`, cost thresholding, horizontal reduction toggles, schedule budget, min/max vector register size, recursion/lookahead depth, strided load/store controls, non-power-of-2 vectorization, copyable element vectorization, and loop-aware cost scaling via `slp-cost-loop-trip-count` and `slp-per-lane-gather-scale`.

Key helper functions establish legality and shape:
- `isValidElementType`, `getValueType`, `getNumElements`, `getWidenedType` normalize scalar/vector element handling.
- `getFullVectorNumberOfElements` / `getFloorFullVectorNumberOfElements` query `TargetTransformInfo` legalization shape.
- Shuffle helpers like `getShufflevectorNumGroups`, `calculateShufflevectorMask`, `isFixedVectorShuffle`, `addMask`, `inversePermutation`, and `reorderScalars` build or reason about vector shuffle masks.
- `getSameOpcode` and `InstructionsState` decide whether a scalar bundle is structurally compatible, including alternate opcodes, swapped compares, vectorizable calls, and “copyable” instructions.
- `BinOpSameOpcodeHelper` recognizes interchangeable integer binops such as `shl x, 1` vs `add x, x`, `mul power-of-two` vs shift, and identity operations.
- Scheduling shortcuts such as `doesNotNeedToBeScheduled`, `areAllOperandsNonInsts`, and `isUsedOutsideBlock` avoid heavy scheduling for trivially placeable nodes.

The central visible class is `slpvectorizer::BoUpSLP`. It owns the vectorization tree, cost model entry points, legality checks, reordering, gather optimization, strided-load/store analysis, external-use extraction, and scheduling state. Important nested symbols include:
- `TreeEntry`: one SLP graph node, with states such as `Vectorize`, `NeedToGather`, `ScatterVectorize`, `StridedVectorize`, `CompressVectorize`, `CombinedVectorize`, and `SplitVectorize`.
- `LookAheadHeuristics`: scores candidate lane pairings using loads, extracts, constants, splats, opcode compatibility, and recursive operand matching.
- `VLOperands`: stores operands by operand-index and lane, then greedily reorders them to improve vectorizability while respecting commutativity and accumulated path operation constraints.
- `ScheduleEntity`, `ScheduleData`, `ScheduleBundle`, `ScheduleCopyableData`, and `BlockScheduling`: model dependency-aware instruction bundling, including memory/control dependencies and special handling for copyable virtual instructions.

Dependencies are broad LLVM IR/analysis infrastructure: `AliasAnalysis`, `ScalarEvolution`, `LoopInfo`, `DominatorTree`, `AssumptionCache`, `DemandedBits`, `TargetTransformInfo`, `TargetLibraryInfo`, `OptimizationRemarkEmitter`, `IRBuilder`, vector utilities, pattern matching, and debug/statistic support. The implementation is tightly coupled to LLVM IR instruction classes, TTI cost/legalization APIs, AA memory dependence checks, and SCEV loop/trip-count reasoning.

Integration role: this file implements the optimization pass backend behind `llvm/Transforms/Vectorize/SLPVectorizer.h`. It uses target and analysis results to decide whether scalar instruction groups can become vector instructions, gathers, shuffles, masked/scatter operations, strided memory operations, or reductions. It also records deleted instructions conservatively and defers actual deletion to avoid stale alias-cache pointer collisions.

Risks and sharp edges visible in this chunk:
- Many profitability decisions depend on target hooks; incorrect TTI responses can cause poor vectorization choices.
- Operand reordering is heuristic and greedy, so local scores may miss globally better layouts.
- Alias and scheduling logic is complex; bugs can cause illegal reordering across memory/control dependencies.
- Copyable/interchangeable instruction handling expands the matching surface and has subtle use-before-def and dependency risks.
- Non-power-of-2, ReVec, strided memory, and per-lane loop scaling are optional paths with higher modeling complexity.
- Several compile-time guards exist (`UsesLimit`, schedule budget, alias-check limits, recursion/lookahead depth), indicating known risk of compile-time blowups.

Study notes: read this chunk as the data model and legality/scoring layer before vector emission. The most important path to trace is: candidate scalar list -> `getSameOpcode` / `InstructionsState` -> operand reordering via `VLOperands` -> `BoUpSLP::buildTree` / `TreeEntry` creation -> scheduling with `BlockScheduling` -> cost and later vectorization. Understanding `TreeEntry::State`, `InstructionsState`, and `ScheduleBundle` is prerequisite for later chunks.

### Chunk 2: `chunk-66d1acdac281-00002-of-00006`

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/SLPVectorizer.cpp` Chunk 2/6

This chunk covers major internals of LLVM’s bottom-up SLP vectorizer, especially tree ordering, load/store vectorization legality, shuffle/reuse handling, gathered-load recovery, and instruction compatibility analysis.

**Purpose**

The visible code manages how scalar instruction bundles become SLP vector tree entries and how those entries are reordered, costed, and classified as vectorizable, gathered, strided, compressed, scatter/gather, or split-vectorized. It also defines graph/DOT traits for visualizing `BoUpSLP`, scheduling-region state, and cleanup of deleted scalar instructions.

**Important Symbols And Configuration**

- `BoUpSLP::BlockScheduling` state tracks per-basic-block scheduling metadata:
  `ScheduleDataMap`, `ScheduledBundles`, `ReadyInsts`, `ScheduleStart`, `ScheduleEnd`, memory-dependence markers, `SchedulingRegionID`, and copyable-element maps.
- `BoUpSLP::TreeEntry` ordering fields are central:
  `Scalars`, `ReorderIndices`, `ReuseShuffleIndices`, `State`, `UserTreeIndex`, `CombinedEntriesWithIndices`.
- `LoadsState` outcomes used here:
  `Vectorize`, `Gather`, `ScatterVectorize`, `StridedVectorize`, `CompressVectorize`.
- Cost/config knobs referenced include:
  `ScheduleRegionSizeBudget`, `SLPReVec`, `SLPCostThreshold`, `DisableTreeReorder`, `MinProfitableStridedLoads`, `MinProfitableStridedStores`, `MaxProfitableStride`, `MaxProfitableUnorderedLoads`, `VectorizeNonPowerOf2`, `SplitAlternateInstructions`, `EnableStridedStores`, `VectorizeCopyableElements`, `MaxPHINumOperands`, `UsesLimit`.
- Analysis dependencies stored on `BoUpSLP`:
  `ScalarEvolution`, `TargetTransformInfo`, `TargetLibraryInfo`, `LoopInfo`, `DominatorTree`, `AssumptionCache`, `DemandedBits`, `DataLayout`, `OptimizationRemarkEmitter`.

**Core Implementation Areas**

- Graph support:
  `GraphTraits<BoUpSLP *>` and `DOTGraphTraits<BoUpSLP *>` expose the SLP tree for graph traversal and DOT rendering, coloring gather nodes red and scatter/strided/compress nodes blue.

- Cleanup:
  `BoUpSLP::~BoUpSLP()` reinserts temporarily detached instructions if needed, drops references, erases deleted instructions, recursively removes dead scalar producers, and under expensive checks verifies the function.

- Reordering helpers:
  `reorderReuses`, `reorderOrder`, `combineOrders`, `isReverseOrder`, `reorderNodeWithReuses`, `TreeEntry::reorderSplitNode`.
  These maintain scalar order, reuse shuffle masks, split-node order, and poison-aware partial orders.

- Gather/load order discovery:
  `findReusedOrderedScalars`, `findPartiallyOrderedLoads`, and `clusterSortPtrAccesses` try to find profitable orders for gather nodes, extract patterns, and partially consecutive load clusters.

- Pointer and memory analysis:
  `arePointersCompatible`, `calculateRtStride`, `buildCompressMask`, `isMaskedLoadCompress`, `isStridedLoad`, `analyzeConstantStrideCandidate`, `analyzeRtStrideCandidate`, and `canVectorizeLoads`.
  These determine whether loads can become normal vector loads, masked loads plus compress shuffles, interleaved loads, strided loads, or masked gathers.

- Cost wrappers:
  `getShuffleCost`, `getScalarizationOverhead`, `getVectorInstrCost`, `getExtractWithExtendCost`, and `getVectorCallCosts`.
  These add SLP/ReVec-specific behavior, especially when a “scalar” lane is itself a fixed vector and should use subvector insert/extract shuffles.

- Vector construction helpers:
  `createInsertVector` and `createExtractVector` build shuffle-based subvector insert/extract operations.

- Tree reordering passes:
  `reorderTopToBottom()` gathers preferred orders from vectorized loads/stores/extracts/PHIs/gathers/external store users and applies the dominant order by vector factor.
  `reorderBottomToTop()` propagates operand order upward when doing so can reduce shuffles and improve operand matching.

- External uses:
  `buildExternalUses()` records scalar values that must be extracted from the vectorized tree because of non-vectorized users, ignored users, extra debug/external values, or many uses.
  `collectUserStores`, `canFormVector`, and `findExternalStoreUsersReorderIndices` look for external store users that can form vector stores and feed that order back into tree ordering.

- Gathered load recovery:
  `gatherPossiblyVectorizableLoads()` clusters scalar loads by parent/type/underlying object and offsets.
  `tryToVectorizeGatheredLoads()` attempts to vectorize delayed gathered loads, including masked gather, consecutive load ranges, interleaved patterns, and postponed load entries.

- Instruction classification:
  `BoUpSLP::getScalarsVectorizationState()` decides whether a scalar bundle can be vectorized based on opcode-specific legality:
  PHI, extract, insert, load, casts, compares, select/arithmetic/logical ops, GEP, store, call, shuffle-vector.
  It rejects unsafe FP vectorization, non-simple loads/stores, padded scalar types, mismatched call targets/bundles, incompatible GEPs, and unsupported shuffles.

- Operand modeling:
  `PHIHandler` aligns PHI operands by incoming block, using dominance reachability and poison for unreachable blocks.
  `InstructionsCompatibilityAnalysis` builds `InstructionsState`, detects copyable elements, selects main opcodes, normalizes commutative operands, and builds per-lane operand vectors for recursive tree construction.

**Dependencies**

This code depends heavily on LLVM IR and analysis APIs:

- IR classes: `Instruction`, `LoadInst`, `StoreInst`, `PHINode`, `CallInst`, `GetElementPtrInst`, `InsertElementInst`, `ExtractElementInst`, `ShuffleVectorInst`, `CmpInst`, `PoisonValue`, `UndefValue`.
- Analysis/costing: `TargetTransformInfo`, `TargetLibraryInfo`, `ScalarEvolution`, `DominatorTree`, `LoopInfo`, `AssumptionCache`, `DataLayout`.
- Support containers/utilities: `SmallVector`, `SmallDenseMap`, `SmallPtrSet`, `SetVector`, `MapVector`, `PriorityQueue`, `APInt`, `InstructionCost`, `SCEV`.
- Vectorization library hooks: `VFDatabase`, `VFShape`, vector intrinsic helpers, masked gather/load/store legality, interleaved and strided load/store legality.

**Integration Role**

This chunk sits in the middle of SLP tree construction and profitability analysis. It decides what shape a vectorized tree should take before code generation: direct vector ops, gathered scalars, masked gather/scatter, compress-load, strided load/store, split alternate-op nodes, or reordered nodes. Later vector emission and scheduling depend on the state, order, masks, and external-use records built here.

**Risks And Edge Cases**

- Ordering code is mask-heavy and poison-aware; incorrect `ReorderIndices` or `ReuseShuffleIndices` handling can silently create wrong lane mappings.
- Pointer-difference logic relies on `ScalarEvolution`, `getPointersDiff`, and underlying object identity; conservative failure is common, but optimistic success must preserve memory semantics.
- Load/store vectorization explicitly rejects padded scalar types because packed vector memory layout can differ from scalar layout.
- Masked gather/compress/strided decisions are cost-model-sensitive and target-dependent; regressions can appear on targets with unusual shuffle or memory intrinsic costs.
- PHI handling must respect unreachable blocks and incoming-block order.
- Copyable-element modeling uses idempotent operands and opcode compatibility; this is powerful but risks changing semantics for non-commutative or exceptional operations, which the code guards against in several places.
- Reordering can increase shuffles if propagated too far; both top-down and bottom-up passes contain profitability and compile-time guards.
- The destructor mutates IR during cleanup; deleted instruction handling assumes uses have been correctly removed.

**Study Notes**

Read this chunk as the legality/profitability core for SLP tree shape decisions. The most important flow is:

1. `buildTree()` calls recursive tree construction.
2. `getScalarsVectorizationLegality()` builds an `InstructionsState`.
3. `getScalarsVectorizationState()` classifies the bundle.
4. For loads/stores, `canVectorizeLoads()` and stride/compress/gather helpers determine memory strategy.
5. Reordering passes adjust lane order to reduce shuffles and expose vector loads/stores.
6. External uses are collected so scalar users can receive extracts after vectorization.

For debugging lane bugs, focus on `reorderOrder`, `reorderReuses`, `reorderTopToBottom`, `reorderBottomToTop`, and `TreeEntry::reorderSplitNode`. For memory-vectorization behavior, focus on `canVectorizeLoads`, `analyzeConstantStrideCandidate`, `analyzeRtStrideCandidate`, and `isMaskedLoadCompress`.

### Chunk 3: `chunk-66d1acdac281-00003-of-00006`

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/SLPVectorizer.cpp`

This chunk covers core mid-pass logic for LLVM’s bottom-up SLP vectorizer: legality filtering, recursive tree construction, tree transformations, shuffle cost modeling, entry cost calculation, tiny-tree rejection heuristics, loop-aware scaling, and spill-cost estimation.

**Purpose**

The visible code decides whether scalar instruction bundles can become vector tree entries, recursively builds `BoUpSLP::VectorizableTree`, transforms profitable special patterns, and computes profitability via `TargetTransformInfo` costs. It handles normal vectorization, gather fallback, split vectorization, strided/scatter/compress load forms, alternate-op shuffles, reductions, and several combined idioms such as FMA, min/max, bitcast reductions, bswap reductions, and compare-bitcast reductions.

**Important symbols and behavior**

- `getScalarsVectorizationLegality(...)` rejects bundles in unreachable/catchswitch blocks, scalable-vector extracts, recursion-depth overflow, duplicated/overlapping tree entries, splats, mixed blocks/opcodes, ephemeral values, unprofitable alternate nodes, and reduction scalars in `UserIgnoreList`.
- `buildTreeRec(...)` is the main recursive builder. It:
  - creates gather nodes for illegal bundles,
  - tries `SplitVectorize` for alternate-op patterns,
  - detects duplicates/reuse shuffles,
  - computes per-instruction vectorization state,
  - validates loop-nest compatibility,
  - schedules bundles through `BlockScheduling`,
  - creates `TreeEntry` nodes by opcode.
- Tree states used heavily here include `Vectorize`, `NeedToGather`, `SplitVectorize`, `CompressVectorize`, `StridedVectorize`, `ScatterVectorize`, and `CombinedVectorize`.
- `canMapToVector(...)` validates aggregate/vector types that can map losslessly to fixed vectors within target register size limits.
- `canReuseExtract(...)` detects extract sequences that can be represented by reusing or shuffling an existing vector/aggregate load.
- `getNumScalarInsts()` and `getNumVectorInsts()` estimate scalar/vector instruction counts while accounting for gathers, external extracts, combined nodes, FMA/minmax fusion, and extract reuse.
- `BaseShuffleAnalysis` and nested `ShuffleCostEstimator` implement mask composition, shuffle look-through, identity detection, build-vector cost estimation, extract-gather cost adjustment, and delayed shuffle cost finalization.
- `transformNodes()` performs graph-level improvements:
  - reorders gather nodes,
  - partially vectorizes gather slices,
  - converts reverse loads/stores to strided operations when cheaper,
  - recognizes interleaved stores,
  - folds select/cmp into min/max or bitcast patterns,
  - folds add/sub + mul into FMA,
  - folds shift/zext/or reductions into bitcast/bswap/load forms,
  - attempts later vectorization of gathered loads.
- `getEntryCost(...)` is the large per-entry cost switch. It computes vector-minus-scalar cost for PHIs, extracts, inserts, casts, compares/selects, arithmetic, GEPs, loads, stores, calls, alternate shuffles, freezes, and combined pseudo-opcodes.
- `isFullyVectorizableTinyTree(...)`, `isTreeTinyAndNotFullyVectorizable(...)`, and `isTreeNotExtendable()` are profitability/early-bail heuristics for small or mostly-gather trees.
- `getScaleToLoopIterations(...)`, `getLoopNestScale(...)`, and `getGatherNodeEffectiveScale(...)` scale costs by loop trip counts, including saturated arithmetic and per-lane gather scaling.
- `getVectorSpillReloadCost(...)` estimates register pressure by target register class and adds spill/reload costs when vector operands/results exceed available registers.
- `getSpillCost()` scans tree live ranges for non-vectorized calls that may force vector values to stay live across calls.

**Dependencies**

This code depends on LLVM analysis and codegen cost APIs:

- CFG/analysis: `DominatorTree`, `LoopInfo`, `ScalarEvolution`, `AssumptionCache`, `DataLayout`.
- Cost modeling: `TargetTransformInfo`, `TargetLibraryInfo`, `InstructionCost`, `IntrinsicCostAttributes`, `MemIntrinsicCostAttributes`.
- IR classes: `Instruction`, `PHINode`, `LoadInst`, `StoreInst`, `CallInst`, `CmpInst`, `SelectInst`, `ShuffleVectorInst`, `ExtractElementInst`, `InsertElementInst`, `GetElementPtrInst`.
- SLP-local structures: `BoUpSLP`, `TreeEntry`, `InstructionsState`, `EdgeInfo`, `ScheduleBundle`, `BlockScheduling`, `InstructionsCompatibilityAnalysis`, `VLOperands`.
- LLVM utilities: `APInt`, `SmallVector`, `SmallDenseMap`, `SmallPtrSet`, `MapVector`, `SetVector`, pattern matching helpers, shuffle mask helpers, and saturating arithmetic helpers.

**Integration role**

This chunk sits in the heart of SLPVectorizer’s profitability pipeline. Earlier discovery code presumably identifies candidate roots; this logic builds a vectorization graph, mutates it into cheaper equivalent forms, and asks target hooks whether replacing scalar code with vector code is profitable. Later code outside the chunk likely uses the resulting `TreeEntry` graph and masks to emit IR.

The visible code is target-sensitive throughout: almost every vectorization decision depends on `TTI`, target register size, legal strided/interleaved access support, intrinsic costs, register pressure, and shuffle costs.

**Risks and edge cases**

- The loop-nest merge logic is subtle. It allows sibling loops only when SCEV proves compatible backedge counts; wrong merging would distort profitability.
- Cost accounting is highly stateful: `MinBWs`, `CombinedOp`, `TransformedToGatherNodes`, `DeletedNodes`, `ExternalUses`, and reuse/reorder masks all affect estimates.
- Shuffle mask composition is complex and sensitive to poison/undef handling, resizing shuffles, REVEC scalar-vector element expansion, and identity/broadcast detection.
- Gather reordering can expose new vectorization but may be reverted if estimated build-vector plus shuffle cost is worse.
- Spill-cost scanning uses bounded CFG walks and memoization; budget exhaustion or incorrect call-free path reasoning could over/underestimate profitability.
- Combined patterns deliberately mark child nodes `CombinedVectorize`; missed or incorrect marking could double-count scalar/vector costs.
- Scalable vectors are explicitly rejected in the extract path shown here.
- Catchswitch blocks are rejected because there is no safe insertion point for required shuffles.
- Several paths rely on assertions about operand entries, masks, fixed vector types, and tree shape; malformed tree state would fail hard in debug builds.

**Study notes**

Read `buildTreeRec()` together with `getEntryCost()`: the former defines what tree states can exist, while the latter defines what each state costs. `transformNodes()` is the bridge between them, changing ordinary tree nodes into cheaper target-aware combined forms.

For shuffle behavior, follow `BaseShuffleAnalysis::createShuffle()` and `ShuffleCostEstimator::finalize()`. They explain why shuffle costs may be delayed and why the apparent tree shape is not always the final cost shape.

For profitability bugs, inspect whether a node is gather/vector/split/combined, whether `ReorderIndices` or `ReuseShuffleIndices` is populated, and whether the target hook being queried matches the intended final IR form.

### Chunk 4: `chunk-66d1acdac281-00004-of-00006`

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/SLPVectorizer.cpp` Chunk `00004/00006`

**Purpose:** This chunk covers a large part of SLP vectorizer cost modeling, tree trimming, gather/shuffle recognition, vector IR emission, external-use extraction, and gather-sequence cleanup. It is centered on `BoUpSLP`, LLVM’s bottom-up SLP vectorization engine.

**Important symbols and behavior:**

- `performExtractsShuffleAction<T>` abstracts multi-step shuffle construction for one or more source vectors plus an optional base vector. It handles undef/poison lanes, vector resizing, identity masks, and two-source shuffle composition.
- `BoUpSLP::calculateTreeCostAndTrimNonProfitable` computes per-entry costs, scales costs by loop iteration context, estimates external extract costs, and trims subtrees when scalar gather reconstruction is cheaper.
- `BoUpSLP::getTreeCost` adds reduction cost, external-use extraction cost, final insertelement reshuffle cost, reduced-bitwidth resize cost, and spill cost. It also decides when keeping original scalar instructions is cheaper than extracting from vectors.
- `tryToGatherSingleRegisterExtractElements` and `tryToGatherExtractElements` detect `extractelement` groups that can be represented as shuffles instead of scalar gathers.
- `isGatherShuffledSingleRegisterEntry` and `isGatherShuffledEntry` detect whether a gather node can reuse existing vectorized tree entries via one- or two-source shuffles.
- `getGatherCost` estimates buildvector/gather cost, accounting for constants, poison/undef sources, scalar insert overhead, and constant-vector shuffles.
- `getLastInstructionInBundle` and `setInsertPointAfterBundle` determine safe insertion points, including special handling for PHIs, gathered loads, split-vectorize entries, copyable elements, unscheduled entries, and dominance ordering.
- `gather` emits buildvector-like IR using `insertelement`, optional root-vector shuffles, integer casts, postponed loop-related inserts, and external-use bookkeeping.
- `ShuffleInstructionBuilder` is the main emission helper for lazy shuffle construction. It tracks up to two input vectors, combines masks, resizes vectors, folds prior shuffles, emits final shuffles, inserts subvectors, and supports delayed gather emission.
- `processBuildVector` builds vector values for gather-like nodes, combining extract shuffles, gather shuffles, constants, splats, reuse masks, subvector insertion, and optional `freeze`.
- `vectorizeTree(TreeEntry *)` emits actual vector IR for many instruction classes: PHI, extract/insert element, casts, compares, select, freeze, arithmetic/binops, loads, stores, GEPs, calls, shuffle/alt-shuffle nodes, and reduced-bitcast forms.
- `vectorizeTree(...)` performs whole-tree emission: schedules blocks, emits special gathered nodes, emits root, resolves postponed gathers, rewrites external scalar users with extracts or reshuffled insertelement chains, queues scalar instructions for deletion, merges debug assignment IDs, and handles reduction cleanup.
- `optimizeGatherSequence` begins cleanup for generated gather/shuffle/extract instructions, including LICM-style hoisting to loop preheaders and CSE worklist ordering by dominator-tree DFS order.

**Dependencies and integration points:**

- Heavily depends on LLVM IR classes: `Value`, `Instruction`, `TreeEntry`, `PHINode`, `LoadInst`, `StoreInst`, `InsertElementInst`, `ExtractElementInst`, `ShuffleVectorInst`, `CmpInst`, `CallInst`.
- Uses LLVM analyses and utilities: `TargetTransformInfo`, `TargetLibraryInfo`, `DominatorTree`, `LoopInfo`, `ScalarEvolution`, `SCEVExpander`, `DataLayout`, pattern matching helpers, `APInt`, `SmallVector`, `SmallDenseMap`, `SmallPtrSet`, `PriorityQueue`.
- Integrates with SLP vectorizer state such as `VectorizableTree`, `ScalarToTreeEntries`, `ValueToGatherNodes`, `DeletedNodes`, `TransformedToGatherNodes`, `ExternalUses`, `MinBWs`, `BlocksSchedules`, `GatherShuffleExtractSeq`, `CSEBlocks`, `PostponedGathers`.
- Emits target-sensitive costs through `TTI` for shuffles, scalarization, extracts, casts, calls, pointer chains, spills, strided memory operations, and vector instruction costs.

**Risks and edge cases visible in this chunk:**

- Cost trimming is delicate: incorrect subtree deletion or gather transformation can produce invalid trees or endless vectorization attempts. Several explicit guards return `InstructionCost::getInvalid()`.
- Poison/undef handling is central. The code distinguishes poison-only undef vectors, undef vectors, frozen splats, non-poison guaranteed values, and less-defined shuffle masks.
- Insertion-point logic is high risk because vectorized values may cross blocks, PHI incoming blocks, EH pads, unreachable blocks, gathered loads, and unscheduled bundles.
- External-use rewriting can clone scalars, reuse existing extracts, emit new extracts, or replace all uses. Incorrect bookkeeping may leave dangling scalar uses or delete needed instructions.
- Reduced bitwidth handling requires careful signedness decisions for casts and external extracts.
- Revectorization (`SLPReVec`) paths support vector-typed “scalars” and require special extract/insert-vector handling.
- The code contains multiple compile-time performance caches, especially around user-list walks, dominance ordering, and `isUsedOutsideBlock`.

**Study notes:**

- Read this chunk as three connected phases: cost/trim decision, vector IR construction, and cleanup/rewrite.
- `TreeEntry` state drives nearly every branch. Important states visible here include `Vectorize`, `NeedToGather`, `SplitVectorize`, `CombinedVectorize`, `CompressVectorize`, `StridedVectorize`, and `ScatterVectorize`.
- Shuffle masks use `PoisonMaskElem` for unused lanes; many transformations depend on preserving or normalizing this convention.
- `ShuffleInstructionBuilder` is the key abstraction to understand before studying vector emission, because many paths defer actual shuffle creation until `finalize`.
- External uses are not simply charged as extracts: the code may keep scalar instructions if cheaper, fold insertelement users into final shuffles, or account for pointer-chain costs when vectorizing GEP-producing roots.
- The load/store handling includes regular contiguous vector loads/stores, compressed loads, masked gathers, and experimental VP strided load/store intrinsics.

### Chunk 5: `chunk-66d1acdac281-00005-of-00006`

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/SLPVectorizer.cpp`

**Purpose**

This chunk implements core SLP vectorizer mechanics: block-local scheduling, store-chain vectorization, horizontal reduction recognition/emission, build-vector/build-aggregate recognition, and the main `SLPVectorizerPass` driver. The code is heavily cost-gated through `TargetTransformInfo` and guarded by dependency analysis to avoid illegal instruction reordering.

**Important Symbols And Configuration**

- `BoUpSLP::BlockScheduling`
  - `tryScheduleBundle`, `buildBundle`, `extendSchedulingRegion`, `initScheduleData`, `calculateDependencies`, `resetSchedule`
  - Models scalar/vector bundle scheduling inside one basic block.
  - Tracks `ScheduleData`, `ScheduleCopyableData`, `ScheduleBundle`, memory dependencies, control dependencies, copyable elements, expanded binops, and ready lists.
- `BoUpSLP::scheduleBlock`
  - Performs final instruction movement after pre-scheduling validates dependency order.
- `BoUpSLP::getVectorElementSize`
  - Infers element width from stores, inserts, loads, extracts, and scalar expression trees.
- `BoUpSLP::collectValuesToDemote` / `computeMinimumValueSizes`
  - Determines whether integer trees can be safely narrowed using demanded bits, sign bits, known bits, and target costs.
- `SLPVectorizerPass::run` / `runImpl`
  - New pass-manager entry point.
  - Pulls `ScalarEvolution`, `TargetTransformInfo`, `TargetLibraryInfo`, `AAResults`, `LoopInfo`, `DominatorTree`, `AssumptionCache`, `DemandedBits`, and `OptimizationRemarkEmitter`.
  - Skips vectorization if `RunSLPVectorization` is false, no vector registers exist, or the function has `NoImplicitFloat`.
- Store vectorization:
  - `vectorizeStoreChain`
  - `StoreChainContext`
  - `RelatedStoreInsts`
  - `vectorizeStores`
  - `collectSeedInstructions`
- List/vector-build vectorization:
  - `tryToVectorizeList`
  - `findBuildAggregate`, `findBuildAggregateRec`, `getAggregateSize`
  - `vectorizeInsertValueInst`, `vectorizeInsertElementInst`
- Horizontal reductions:
  - `HorizontalReduction`
  - `getRdxKind`
  - `matchAssociativeReduction`
  - `matchOrderedReduction`
  - `tryToReduce`
  - `tryToReduceOrdered`
  - `emitReduction`
  - `getReductionCost`
- Visible tuning/configuration:
  - `SLPCostThreshold`
  - `VectorizeNonPowerOf2`
  - `ShouldVectorizeHor`
  - `EnableStridedStores`
  - `MaxProfitableStride`
  - `MinProfitableStridedStores`
  - `SLPReVec`
  - `RecursionMaxDepth`
  - `ScheduleRegionSizeLimit`
  - `MaxMemDepDistance`
  - `AliasedCheckLimit`
  - `UsesLimit`

**Dependencies**

This code depends on LLVM IR classes and utilities: `Instruction`, `StoreInst`, `LoadInst`, `PHINode`, `InsertElementInst`, `InsertValueInst`, `ShuffleVectorInst`, `IntrinsicInst`, `FixedVectorType`, `DataLayout`, `IRBuilder`, `PatternMatch`, `KnownBits`, `APInt`, `MemoryLocation`, and dominance/loop/alias analyses.

Target integration is central: profitability and legality are queried through `TargetTransformInfo`, `TargetLibraryInfo`, register counts, vector-part counts, intrinsic costs, reduction costs, cast costs, shuffle costs, and store minimum VF.

**Integration Role**

The chunk sits on the hot path of LLVM’s SLP pass. `runImpl` scans basic blocks in post-order, collects store and GEP seeds, vectorizes store chains and reductions, then optimizes gather/shuffle/extract sequences after successful changes.

Scheduling is the correctness layer between tree construction and IR mutation. Before vectorizing a tree, bundles are checked for def-use, memory, control, copyable-element, and expanded-binop dependencies. Final scheduling then physically moves instructions while preserving the validated order.

Store vectorization builds related store groups by pointer distance, forms stride-aware contexts, probes candidate vectorization factors, and records failed/non-schedulable attempts to limit compile time.

Horizontal reduction support recognizes arithmetic, logical, min/max, FP min/max, and ordered `fadd` patterns, then vectorizes profitable subtrees and emits scalar or vector reductions as appropriate.

**Risks And Edge Cases**

- Scheduling has many conservative `std::nullopt` exits around copyable elements, PHI parents, split vectorization, expanded binops, and reused values. These guard known dependency-accounting hazards.
- Memory dependency modeling intentionally uses limits (`AliasedCheckLimit`, `MaxMemDepDistance`) to cap compile-time cost, which can force conservative dependencies.
- Poison semantics are explicitly handled for boolean logical reductions using `freeze`; missed cases here would be correctness-sensitive.
- Ordered reductions are narrower in scope: visible support is focused on ordered `FAdd`.
- Demotion/narrowing relies on demanded bits, sign bits, and known-nonnegative analysis; wrong assumptions could miscompile integer narrowing.
- Non-power-of-2 vectorization is conditionally allowed and must pass target legality/profitability checks.
- Store-chain probing includes compile-time controls (`MaxAttempts`, cached range sizes, non-schedulable VF ranges) because repeated tree building can be expensive.
- Aggregate recognition only accepts homogeneous aggregate shapes and bails out on unclear indexing or deleted insert instructions.

**Study Notes**

Read this chunk as three connected subsystems:

1. Scheduling correctness: `tryScheduleBundle`, `calculateDependencies`, and `scheduleBlock`.
2. Profitability and seed discovery: `vectorizeStoreChain`, `tryToVectorizeList`, `collectSeedInstructions`.
3. Reduction recognition/emission: `HorizontalReduction` and `vectorizeHorReduction`.

The most important invariant is that vectorization only proceeds after the scheduler proves a dependency-safe ordering and cost modeling proves the vector form beats scalar code by `SLPCostThreshold`.

### Chunk 6: `chunk-66d1acdac281-00006-of-00006`

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/SLPVectorizer.cpp`

This chunk implements several late-stage SLP vectorization entry points for a `BasicBlock`, especially cases that are not direct “vectorize this instruction” roots: compares, insert chains, PHIs, stores, GEP index computations, calls, atomics, returns, and operand chains feeding otherwise non-vectorizable roots.

Important symbols and helpers:

- `SLPVectorizerPass::vectorizeCmpInsts` handles compare instructions in three phases: reduction discovery through compare operands, direct operand vectorization via `tryToVectorize`, then grouped compare-list vectorization using `tryToVectorizeSequence`.
- `isNonVectorizableInst` identifies roots whose result cannot be directly vectorized but whose operands may be useful vector seeds. Visible cases include non-trivially-vectorizable calls, atomics, and returns.
- `forEachOperandChainCandidate` abstracts operand selection for calls, `AtomicRMWInst`, `AtomicCmpXchgInst`, stores, and returns.
- `SLPVectorizerPass::vectorizeNonVectorizableInsts` first searches for horizontal reductions feeding these roots, then groups operand instructions by a structural `OperandGroupKey` before attempting vectorization.
- `SLPVectorizerPass::vectorizeInserts` processes `InsertElementInst` / `InsertValueInst` roots in multiple passes: max-VF build-vector matching, horizontal reductions, full build-vector matching, then postponed vectorization.
- `SLPVectorizerPass::vectorizeChainsInBlock` is the main orchestration loop for a block. It vectorizes PHI groups, reductions, postponed inserts/compares/non-vectorizable roots, store operand chains, and FMA retry candidates.
- `SLPVectorizerPass::vectorizeGEPIndices` attempts to vectorize non-constant GEP index computations, filtering constant-difference GEPs using ScalarEvolution.
- `SLPVectorizerPass::vectorizeStoreChains` groups stores by type and compatibility, then vectorizes reversed store chains to respect memory ordering.

Key configuration and feature flags visible here:

- `SLPReVec` allows wider handling of existing vector values in several root filters.
- `NonVectReductions` controls whether operand-chain seeding is allowed for non-reduction contexts and multi-argument calls.
- `ShouldStartVectorizeHorAtStore` affects whether stores trigger horizontal reduction vectorization.
- `ForcePostProcessStoresOperands` and `SLPCostThreshold` gate late store operand-chain vectorization.
- `MaxPHINumOperands` bounds PHI analysis.
- `getMaxVecRegSize`, `getVectorElementSize`, and target cost calls constrain GEP-index and store post-processing profitability.

Dependencies are tightly coupled to LLVM analysis and IR utilities: `DominatorTree` for ordering and reachability, `LoopInfo` for reduction root discovery, `ScalarEvolution` for GEP filtering, `TargetTransformInfo` and `TargetLibraryInfo` for legality/profitability and call classification, `DataLayout` for scalar/vector sizing, and LLVM containers such as `SmallVector`, `SmallSetVector`, `SmallPtrSet`, `SetVector`, and `SmallDenseMap`.

Integration role: this code sits at the block-level SLP discovery layer. It gathers scalar IR patterns into candidate bundles, sorts them into deterministic compatible sequences, and delegates actual tree construction/costing/emission to lower-level routines such as `tryToVectorizeSequence`, `tryToVectorizeList`, `tryToVectorize`, `vectorizeRootInstruction`, `vectorizeStores`, and insert-specific vectorizers.

Risks and sharp edges:

- Iterator invalidation is actively managed by restarting block scans after vectorization deletes instructions.
- Compatibility sorting relies heavily on dominance DFS numbers, instruction opcode, parent block identity, type IDs, scalar size, and program order.
- Store vectorization is conservative around value compatibility, parent blocks, memory order, and compile-time cost.
- Post-process sets must avoid premature vectorization of instructions that are intended to be handled together later.
- The GEP-index path intentionally removes candidates with constant SCEV differences or duplicate indices, which avoids unprofitable bottom-up vectorization but may skip some cases.
- Calls are filtered carefully: inline asm, assume-like intrinsics, memory intrinsics, trivially vectorizable intrinsics, VFDatabase mappings, pointer-heavy argument patterns, and vector-returning calls are treated specially.

Study notes:

- Read `vectorizeChainsInBlock` as the central scheduler: it first handles PHIs, then walks each instruction, collecting roots for delayed processing.
- The repeated pattern is: collect candidates, sort by stable structural properties, check pairwise compatibility, then call `tryToVectorizeSequence`.
- `vectorizeNonVectorizableInsts` is important because it expands SLP beyond normal vector roots by using operands of calls, atomics, returns, and stores as vectorization seeds.
- Store handling appears in two places: regular store-chain vectorization through `vectorizeStoreChains`, and late operand-chain vectorization for stores collected during block traversal.
