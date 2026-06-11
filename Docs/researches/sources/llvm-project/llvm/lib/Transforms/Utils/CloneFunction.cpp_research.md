# Research: sources/llvm-project/llvm/lib/Transforms/Utils/CloneFunction.cpp

Source group: `group-006687-57c3fc2f22c2`
Grouped report: `Docs/researches/groups/group-006687-57c3fc2f22c2_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/CloneFunction.cpp`
- Purpose: main implementation of LLVM’s function/block cloning and clone-with-pruning infrastructure, including metadata/debug-info remapping, loop cloning helpers, and noalias-scope adaptation.
- Important symbols: `CloneBasicBlock`, `CloneFunctionAttributesInto`, `CloneFunctionMetadataInto`, `CloneFunctionBodyInto`, `CloneFunctionInto`, `CloneFunction`, `CloneAndPruneIntoFromInst`, `CloneAndPruneFunctionInto`, `cloneLoopWithPreheader`, `DuplicateInstructionsInSplitBetween`, plus noalias helpers and `mapAtomInstance`.
- Dependencies: broad IR and analysis surface: `ValueMapper`, debug info classes, `ConstantFoldInstruction`, `simplifyInstruction`, `DomTreeUpdater`, `LoopInfo`, `BasicBlockUtils`, `Local.h`, and intrinsic/strictfp support.
- Integration role: foundational utility used by inlining, outlining, partial cloning, loop transforms, and module cloning. It owns many of the invariants around operand remapping, block-address preservation, debug metadata handling, and selective DCE during cloning.
- Risks: extremely correctness-sensitive. Areas to watch are debug-info identity-vs-clone policy, remapping of block addresses and metadata, PHI repair after pruning, strictfp constrained-intrinsic rewriting, and post-clone CFG cleanup. Small mistakes here can silently corrupt IR.
- Study notes: there are two distinct cloning styles: exact cloning (`CloneFunctionInto`) and reachability/pruning cloning (`CloneAndPruneIntoFromInst`). The latter aggressively folds branches/switches, removes dead blocks, simplifies instructions, and then repairs PHIs/debug records after the CFG is finalized.
