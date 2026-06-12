# Research: sources/llvm-project/mlir/lib/Dialect/Affine/Transforms/LoopFusion.cpp

## Purpose
This file implements the affine loop fusion pass. It greedily fuses affine loop nests with producer/consumer or sibling input-reuse relationships to improve locality, reduce intermediate storage, and optionally create private local buffers in a faster memory space.

## Important APIs/data structures
`LoopFusion` derives from `AffineLoopFusionBase` and operates block-by-block. The main implementation object is `GreedyFusion`, which owns a `MemRefDependenceGraph`, a worklist, local-buffer threshold, optional fast memory space, maximal-fusion mode, and compute tolerance. Important helper concepts include `ComputationSliceState`, `FusionStrategy`, `FusionResult`, `MemRefRegion`, `LoopNestStats`, `LoopNestStateCollector`, and `MemRefDependenceGraph::Node/Edge`. Key helpers include `canRemoveSrcNodeAfterFusion`, `getProducerCandidates`, `gatherProducerConsumerMemrefs`, `isEscapingMemref`, `createPrivateMemRef`, and `isFusionProfitable`.

## Control Flow
`runOnOperation` visits regions and runs fusion only on blocks with at least two top-level affine loops. `runOnBlock` builds a `MemRefDependenceGraph`, creates `GreedyFusion`, and dispatches by `FusionMode`: producer/consumer only, sibling only, or the default greedy sequence. Producer/consumer fusion initializes a worklist, evaluates each destination loop, sinks sequential loops to increase possible fusion depth, finds producer candidates from incoming memref edges, computes legal slices using `canFuseLoops`, applies cyclic-dependence restrictions, runs profitability unless maximal fusion is enabled, fuses with `fuseLoops`, moves the fused loop to a dependence-preserving insertion point, updates graph edges, optionally privatizes memrefs, refreshes node load/store state, and erases the source loop when legal. Sibling fusion finds independent sibling loops that load the same memref, computes legal input-reuse slices, requires maximal slices because the sibling is erased, fuses the sibling into the destination, updates graph state, and erases the old sibling loop.

## Dependencies
The file depends heavily on affine dependence analysis, loop analysis, affine structures, loop fusion utilities, loop utilities, memref dialect allocs, affine/memref access interfaces, dominance, debug logging, and generated pass declarations. Private buffer creation uses memref region analysis and `replaceAllMemRefUsesWith`.

## Integration Points
`createLoopFusionPass` exposes configurable fusion with fast memory space, local buffer threshold, maximal fusion, and fusion mode. The pass integrates with data-copy/locality pipelines, affine scalar replacement, and later canonicalization because it can produce privatized memrefs and fused nests with adjusted slices.

## Risks
The implementation is intentionally heuristic and currently limited. Producer/consumer profitability is strongest for single-store cases; multi-store cases use a reduced compute-tolerance check. Private memrefs require computable constant regions and identical store access functions for multiple stores. Escaping memrefs and non-affine uses restrict removal and privatization. Cyclic source dependences force zero redundant computation unless maximal fusion can prove no extra compute. The pass ignores blocks where dependence graph initialization fails and silently skips many unsupported cases.

## Test/build signals
Tests should cover producer/consumer fusion, sibling input-reuse fusion, fusion modes, maximal vs profitable fusion, compute tolerance, cyclic dependence handling, escaping memrefs, private memref allocation and memory-space selection, graph edge updates, source erasure legality, and failed graph initialization. Build coverage requires affine analysis/fusion utilities and memref dialect support.
