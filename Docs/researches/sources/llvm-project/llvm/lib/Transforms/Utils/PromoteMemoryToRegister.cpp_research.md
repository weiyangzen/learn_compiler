# Research: sources/llvm-project/llvm/lib/Transforms/Utils/PromoteMemoryToRegister.cpp

Source group: `group-006694-af42f9f8d943`
Grouped report: `Docs/researches/groups/group-006694-af42f9f8d943_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/PromoteMemoryToRegister.cpp`
Purpose: core `mem2reg` implementation: promotes promotable allocas to SSA registers by rewriting loads/stores, inserting PHIs, and preserving debug/assignment-tracking info.

Important symbols/configuration: `isAllocaPromotable()` defines admissible alloca uses; fast paths are `rewriteSingleStoreAlloca()` and `promoteSingleBlockAlloca()`; full SSA path uses `AllocaInfo`, `ForwardIDFCalculator`, `QueuePhiNode()`, `ComputeLiveInBlocks()`, and `RenamePass()`. Debug handling is extensive via `AssignmentTrackingInfo`, `DbgVariableRecord`, `ConvertDebugDeclareToDebugValue`, and `DVRAssignsToDelete`.

Dependencies/integration: depends on dominators, assumption cache, instruction simplification, value tracking, IDF, and debug-info subsystems. `PromoteMemToReg()` is the external entry point used widely by canonical optimization pipelines.

Risks: promotion only applies to a narrow use pattern; unresolved/unreachable cases are patched with poison incoming PHI values; metadata-to-assume conversion can introduce new `llvm.assume` or even unreachable side effects for `!noundef`+undef loads; debug-info maintenance is complex and correctness-sensitive.

Study notes: the implementation is performance-tuned around common cases and large blocks (`LargeBlockInfo`). The rename phase tracks both values and debug locations, and later iteratively simplifies inserted PHIs.
