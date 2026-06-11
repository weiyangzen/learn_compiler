# Research: sources/llvm-project/llvm/unittests/Transforms/Utils/LocalTest.cpp

Source group: `group-007270-3fc14ead2d0d`
Grouped report: `Docs/researches/groups/group-007270-3fc14ead2d0d_research.md`

## `sources/llvm-project/llvm/unittests/Transforms/Utils/LocalTest.cpp`
Purpose: broad unit coverage for `llvm/Transforms/Utils/Local.h`, especially destructive CFG/IR cleanup and debug-info preservation. Important symbols include `RecursivelyDeleteDeadPHINode`, `EliminateDuplicatePHINodes`, `replaceDbgDeclare`, `MergeBasicBlockIntoOnlyPred`, `ConstantFoldTerminator`, `changeToUnreachable`, `findDbgUsers/findDbgValues`, `replaceAllDbgUsesWith`, `removeUnreachableBlocks`, `simplifyCFG`, `canReplaceOperandWithVariable`, `getExpressionForConstant`, and `DbgVariableRecord` RAUW behavior. Dependencies are heavy on IR parsing/building, `DomTreeUpdater`, `PostDominatorTree`, `TargetTransformInfo`, debug metadata classes, and verifier APIs; integration role is to pin contracts between local IR simplification helpers and dominance/debug-info maintenance. Risks/study notes: this file is a good map of “must preserve debug records while mutating IR”; many assertions depend on exact placement/count of dbg records and on both eager/lazy domtree update strategies, so behavior changes in metadata attachment or tree update semantics will break tests quickly.
