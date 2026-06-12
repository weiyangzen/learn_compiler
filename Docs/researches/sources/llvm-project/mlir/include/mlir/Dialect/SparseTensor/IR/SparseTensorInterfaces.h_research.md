# Research: sources/llvm-project/mlir/include/mlir/Dialect/SparseTensor/IR/SparseTensorInterfaces.h

## Purpose
Public C++ wrapper for SparseTensor operation interfaces, with a declaration for the shared implementation helper used by staged-with-sort sparse operations.

## Important APIs/data structures
- Forward-declares `PatternRewriter` and `StageWithSortSparseOp`.
- `detail::stageWithSortImpl(StageWithSortSparseOp, PatternRewriter &, Value &tmpBufs)` is the default implementation target for the generated interface method.
- Includes generated `SparseTensorInterfaces.h.inc`.

## Control flow
Ops implementing the generated `StageWithSortSparseOp` interface can call the default staging helper during rewrites to produce a temporary unordered representation and sort it as needed.

## Dependencies
Depends on MLIR op definition infrastructure and generated interface includes.

## Integration points
Used by SparseTensor conversion/rewriting code for operations that need an intermediate unordered stage plus sorting, such as format conversion or concatenation cases.

## Risks
The generated interface and helper declaration must stay synchronized. The temporary buffer output parameter must be handled carefully by callers and rewriters.

## Test/build signals
Build validates generated interface inclusion and helper signature. Rewrite tests should exercise operations implementing stage-with-sort behavior.
