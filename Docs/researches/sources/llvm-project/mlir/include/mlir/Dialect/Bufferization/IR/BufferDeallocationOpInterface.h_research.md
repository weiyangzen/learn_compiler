# Research: sources/llvm-project/mlir/include/mlir/Dialect/Bufferization/IR/BufferDeallocationOpInterface.h

## Purpose
Declares the deallocation interface support code, ownership lattice, and state used by ownership-based buffer deallocation.

## Important APIs/Data Structures
`ValueComparator`, `Ownership`, `DeallocationOptions`, `DeallocationState`, and `deallocation_impl::insertDeallocOpForReturnLike` are the central declarations. Generated `BufferDeallocationOpInterface` declarations are included at the end.

## Control Flow
The deallocation pass builds a `DeallocationState`, tracks ownership per memref/block, computes live memrefs and retain sets, inserts `bufferization.dealloc` operations, and lets ops implement process/materialization hooks via the generated interface.

## Dependencies
It depends on MLIR liveness analysis, operations, symbol tables, LLVM containers, and generated interface code.

## Integration Points
Used by the ownership-based buffer deallocation pass and by external models for terminators, calls, branches, and return-like operations.

## Risks
Ownership state has three lattice states; incorrect joins can cause leaks or double frees. Liveness is cached while IR is modified, so `mapValue` must be used when values are replaced.

## Test/Build Signals
Compilation of deallocation passes and tests for private function ownership, branch retain sets, return-like dealloc insertion, and no use-after-free IR validate it.
