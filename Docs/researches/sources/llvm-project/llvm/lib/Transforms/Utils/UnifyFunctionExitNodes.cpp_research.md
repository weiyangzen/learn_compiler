# Research: sources/llvm-project/llvm/lib/Transforms/Utils/UnifyFunctionExitNodes.cpp

Source group: `group-006697-06dfe08f4139`
Grouped report: `Docs/researches/groups/group-006697-06dfe08f4139_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/UnifyFunctionExitNodes.cpp`
Purpose: forces a function to have at most one `return` block and one `unreachable` block.

Important symbols/configuration:
- `unifyUnreachableBlocks` collects blocks ending in `UnreachableInst`, creates `UnifiedUnreachableBlock`, replaces original terminators with branches to it.
- `unifyReturnBlocks` collects blocks ending in `ReturnInst`, creates `UnifiedReturnBlock`, optionally inserts a `PHINode` named `UnifiedRetVal`, and branches all old return blocks to the new one.
- `UnifyFunctionExitNodesPass::run` returns `PreservedAnalyses::all()` only if nothing changed.

Dependencies:
- Basic IR construction: `BasicBlock::Create`, `ReturnInst::Create`, `UncondBrInst::Create`, `PHINode::Create`.

Integration role:
- Structural CFG normalization useful for later passes that prefer single-exit functions.

Risks:
- No analysis preservation beyond the default empty `PreservedAnalyses` when changed.
- Rewrites terminators directly; any pass relying on original exit-block identities must run before this.

Study notes:
- The pass treats return and unreachable exits independently; a function can end up with both a unified return block and a unified unreachable block.
