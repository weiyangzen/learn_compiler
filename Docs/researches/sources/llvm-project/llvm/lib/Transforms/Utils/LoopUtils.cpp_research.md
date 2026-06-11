# Research: sources/llvm-project/llvm/lib/Transforms/Utils/LoopUtils.cpp

Source group: `group-006693-d69862c51cf6`
Grouped report: `Docs/researches/groups/group-006693-d69862c51cf6_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/LoopUtils.cpp`
Purpose: shared loop-transformation utility layer for CFG surgery, loop metadata, trip-count/probability handling, reduction construction, runtime alias checks, exit-value rewriting, and partial-IV-condition discovery.

Important symbols/configuration:
- `formDedicatedExitBlocks`, `deleteDeadLoop`, `breakLoopBackedge` mutate loop CFG while coordinating `DominatorTree`, `LoopInfo`, optional `MemorySSA`, and `ScalarEvolution`.
- Metadata helpers: `addStringMetadataToLoop`, `makeFollowupLoopID`, `getOptionalElementCountLoopAttribute`, plus transform-hint queries such as `hasUnrollTransformation`, `hasVectorizeTransformation`, `hasLICMVersioningTransformation`.
- Profiling/trip count: `estimateLoopTripCount`, `getLoopEstimatedTripCount`, `setLoopEstimatedTripCount`, `getLoopProbability`, `setLoopProbability`; behavior is gated in part by external `ProfcheckDisableMetadataFixes`.
- Reduction helpers map `RecurKind` to intrinsics/opcodes and build scalar/shuffle/loop reductions: `getReductionIntrinsicID`, `createMinMaxOp`, `getShuffleReduction`, `expandReductionViaLoop`, `createSimpleReduction`, `createOrderedReduction`.
- Runtime checking: `addRuntimeChecks`, `addDiffRuntimeChecks`; pointer-bound expansion may hoist checks across an outer loop.
- Exit rewriting: `rewriteLoopExitValues` computes SCEV exit values and rewrites LCSSA phis, optionally aggressively if `canLoopBeDeleted`.

Dependencies:
- Heavy coupling to LLVM analyses and IR mutation helpers: `LoopInfo`, `ScalarEvolution`, `MemorySSA`, `DomTreeUpdater`, `LoopAccessAnalysis`, `SCEVExpander`, profiling metadata utilities, debug-info support.
- Relies on loop-simplify/LCSSA invariants in many entry points.

Integration role:
- Foundational utility implementation used by many loop passes; this file centralizes correctness-sensitive update patterns so individual transforms can reuse them instead of reimplementing CFG/metadata/analysis maintenance.

Risks:
- Many routines assume exact loop shapes: unique exits, single latch, dedicated exits, LCSSA, or specific latch branch form. Callers that violate preconditions will trip asserts or get silent no-op behavior.
- `deleteDeadLoop` is especially delicate: CFG rewiring, PHI rewriting, unreachable-use poisoning, debug record relocation, MSSA/DT/LI teardown must stay ordered.
- Metadata-based trip count/probability logic mixes legacy branch weights with loop metadata; nested/shared latch cases are explicitly restricted.
- SCEV-based exit rewriting can be skipped for “high cost” expansions or hard in-loop users, so profitability/correctness hinges on conservative filters.

Study notes:
- Read `deleteDeadLoop`, `rewriteLoopExitValues`, and `hasPartialIVCondition` first; they show the file’s dominant pattern: prove structural preconditions, mutate IR, then explicitly repair analyses/metadata.
- The reduction section is a useful map between recurrence kinds and scalar/vector lowering strategies.
- The runtime-check helpers connect LoopAccessAnalysis pointer groups to emitted IR conditions.
