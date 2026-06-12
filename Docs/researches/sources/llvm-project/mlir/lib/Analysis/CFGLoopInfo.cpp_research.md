# Research: sources/llvm-project/mlir/lib/Analysis/CFGLoopInfo.cpp

## Purpose
Provides MLIR CFG loop information by instantiating LLVM generic loop info templates for `mlir::Block` and `mlir::CFGLoop`.

## Important APIs/data structures
Explicit template instantiations cover `llvm::LoopBase<mlir::Block, mlir::CFGLoop>` and `llvm::LoopInfoBase<mlir::Block, mlir::CFGLoop>`. `CFGLoop` wraps a loop header block. `CFGLoopInfo` analyzes a `DominatorTreeBase<Block, false>`.

## Control Flow
Constructing `CFGLoopInfo` calls `analyze(domTree)` from LLVM's generic loop info implementation. `CFGLoop` construction delegates to `LoopBase`.

## Dependencies
Depends on `mlir/Analysis/CFGLoopInfo.h` and LLVM `GenericLoopInfoImpl.h`.

## Integration Points
MLIR analyses and transforms can use LLVM loop abstractions over MLIR CFG blocks when a dominator tree is available.

## Risks
Correctness depends on a valid dominator tree for the region CFG. This file only instantiates and delegates; loop semantics follow LLVM's generic loop algorithm.

## Test/build signals
Build validates template instantiation. Tests should exercise loop detection over MLIR blocks, nested loops, irreducible CFG behavior as defined by LLVM loop info, and updates when dominator tree inputs change.
