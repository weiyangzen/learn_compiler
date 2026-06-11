# Research: sources/llvm-project/llvm/lib/Transforms/Utils/Local.cpp

Source group: `group-006691-e40f144b23d7`
Grouped report: `Docs/researches/groups/group-006691-e40f144b23d7_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/Local.cpp`

- Purpose: large grab-bag of local IR/CFG rewrite helpers used across LLVM transforms. Visible clusters are terminator folding, dead-instruction deletion, empty-block/PHI cleanup, debug-info preservation/salvage, metadata merging/copying, invoke/call conversion, unreachable-block cleanup, alignment enforcement, dominated-use rewriting, and idiom recognition for `bswap`/`bitreverse`.
- Important symbols/config:
  - Stats/options: `NumRemoved`, `NumPHICSEs`, `PHICSEDebugHash`, `PHICSENumPHISmallSize`, `MaxPhiEntriesIncreaseAfterRemovingEmptyBlock`, `BitPartRecursionMaxDepth`.
  - CFG simplifiers: `ConstantFoldTerminator`, `MergeBasicBlockIntoOnlyPred`, `TryToSimplifyUncondBranchFromEmptyBlock`, `removeUnreachableBlocks`, `changeToUnreachable`, `removeUnwindEdge`, `changeToCall`, `changeToInvokeAndSplitBasicBlock`.
  - DCE helpers: `isInstructionTriviallyDead`, `wouldInstructionBeTriviallyDead`, `RecursivelyDeleteTriviallyDeadInstructions`, `RecursivelyDeleteDeadPHINode`, `SimplifyInstructionsInBlock`.
  - PHI handling: `EliminateDuplicatePHINodes*`, PHI redirection helpers, thresholded PHI-entry growth guard.
  - Debug handling: `LowerDbgDeclare`, `ConvertDebugDeclareToDebugValue` overloads, `insertDebugValuesForPHIs`, `replaceDbgDeclare`, `replaceDbgValueForAlloca`, `salvageDebugInfo*`, `replaceAllDbgUsesWith`, `dropDebugUsers`, `remapDebugVariable`.
  - Metadata/alignment: `combineMetadata`, `copyMetadataForLoad`, `copyNonnullMetadata`, `copyRangeMetadata`, `tryEnforceAlignment`, `getOrEnforceKnownAlignment`, `patchReplacementInstruction`.
  - Misc IR utilities: `recognizeBSwapOrBitReverseIdiom`, `callsGCLeafFunction`, `canReplaceOperandWithVariable`, `invertCondition`, `inferAttributesFromOthers`, `OverflowTracking`.
- Dependencies/integration:
  - Heavily tied to LLVM IR plus analyses: `TargetLibraryInfo`, `DominatorTree`/`DomTreeUpdater`, `MemorySSAUpdater`, `ScalarEvolution`-adjacent value reasoning via `ValueTracking` and `InstructionSimplify`, debug metadata APIs, branch/profile metadata, operand bundles, and `PatternMatch`.
  - Integration style is “utility backbone”: callers can request structural rewrites while optionally keeping domtree and MemorySSA coherent.
- Risks:
  - Many helpers require optional analysis updaters; calling without matching updater behavior can leave analyses stale.
  - CFG rewrites must preserve PHIs, loop metadata, block-address semantics, and profile weights; code contains many targeted special cases because this is easy to get wrong.
  - Debug salvage is intentionally conservative; unsupported patterns degrade to kill/poisoned locations.
  - Metadata merging is policy-heavy and subtle; incorrect reuse can overstate aliasing, ranges, nonnull/noundef, or profiling facts.
  - `recognizeBSwapOrBitReverseIdiom` relies on bounded recursive provenance analysis and only supports relatively constrained bit patterns/types.
- Study notes:
  - Read in slices, not top-to-bottom: `ConstantFoldTerminator` -> DCE helpers -> empty-block/PHI merging -> debug pipeline -> metadata helpers.
  - Several routines encode invariants not obvious from signatures, especially “loop metadata on latch branches”, “undef/poison PHI equivalence”, and “debug users may need salvage/move to avoid use-before-def”.
  - Good anchor functions for cross-repo references are `ConstantFoldTerminator`, `RecursivelyDeleteTriviallyDeadInstructions`, `LowerDbgDeclare`, and `combineMetadataForCSE`.
