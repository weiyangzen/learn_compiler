# Research: sources/llvm-project/mlir/include/mlir/IR/Iterators.h

## Purpose
`Iterators.h` defines traversal adaptors used with MLIR IR visitors and walk APIs. It supplies reverse traversal and dominance-aware traversal policies without placing them in `Visitors.h`, avoiding a cyclic dependency through `Operation.h`.

## Important APIs/Data Structures
- `ReverseIterator` wraps `ForwardIterator::makeIterable` in `llvm::reverse`.
- `ForwardDominanceIterator<SkipGraphRegion>` traverses operations and regions in forward dominance order where possible. For regions, it uses depth-first traversal from the entry block and omits unreachable blocks.
- `ReverseDominanceIterator<SkipGraphRegion>` traverses operations and regions in reverse-like order. For regions, it uses postorder traversal over the region graph.
- The `SkipGraphRegion` template parameter controls whether graph regions without SSA dominance are skipped.

## Control Flow
Traversal policy is selected statically by the iterator type. For blocks and operations, reverse iterators adapt the forward iterable. For regions, dominance iterators check whether the region is empty and whether graph regions should be skipped. Forward dominance traversal starts depth-first at the first block; reverse dominance traversal builds a local `Traversal` wrapper around LLVM postorder traversal and exposes block references through pointee iterators.

## Dependencies
The file includes `Operation.h`, `RegionGraphTraits.h`, `RegionKindInterface.h`, MLIR LLVM support, LLVM depth-first iterators, and LLVM postorder iterators. It depends on `ForwardIterator` from MLIR visitor infrastructure and `mayHaveSSADominance` from region-kind support.

## Integration Points
These policies plug into MLIR walk/visitor APIs that need consistent order over operations, blocks, and regions. Dominance-sensitive transformations can use them to visit definitions before users in SSACFG regions or users before definitions in reverse traversal. Region-kind interfaces determine whether graph regions are safe for dominance assumptions.

## Risks
Unreachable blocks are not visited in dominance traversals, so passes that must touch every block need a different iterator. Blocks may not be erased during dominance traversal. Graph regions either lose dominance guarantees or are skipped, depending on `SkipGraphRegion`. For unregistered operations, regions are treated as SSACFG because `mayHaveSSADominance` returns true, which can hide missing dialect registration in tests.

## Test/Build Signals
Traversal tests should cover normal regions, graph regions, empty regions, unreachable blocks, cyclic CFGs, and both `SkipGraphRegion` settings. Transformation tests using these iterators should assert behavior when blocks are unreachable and should not erase blocks mid-traversal.
