# Research: sources/llvm-project/mlir/include/mlir/Analysis/CFGLoopInfo.h

## Purpose
This header adapts LLVM's generic loop-info infrastructure to MLIR CFG blocks. It identifies natural loops in region bodies and exposes loop-depth/loop-structure information over `mlir::Block`.

## Important APIs/Data Structures
`CFGLoop` derives from `llvm::LoopBase<mlir::Block, mlir::CFGLoop>`. `CFGLoopInfo` derives from `llvm::LoopInfoBase<mlir::Block, mlir::CFGLoop>` and is constructed from an MLIR block dominator tree. The header also declares extern template instantiations for LLVM loop base types.

## Control Flow
Clients compute a dominator tree over MLIR blocks, then construct `CFGLoopInfo` from it. LLVM's loop-info algorithms populate loop structures that clients query through inherited LoopInfo APIs.

## Dependencies
It depends on `mlir/IR/Dominance.h`, `mlir/IR/RegionGraphTraits.h`, and `llvm/Support/GenericLoopInfo.h`.

## Integration Points
The analysis integrates MLIR region CFGs with LLVM's loop analysis abstractions. Transformations that need natural-loop structure can use `CFGLoopInfo` instead of reimplementing loop discovery for MLIR blocks.

## Risks
The analysis is for CFG loops formed by blocks and dominator-tree relationships; it is not the same as dialect-level structured loop analysis. Consumers must ensure the dominator tree matches the region/body being analyzed.

## Test/Build Signals
Tests should build regions with natural loops, compute dominance, construct `CFGLoopInfo`, and verify loop membership and depth. Build signals include successful extern-template linkage with LLVM loop-info implementation.
