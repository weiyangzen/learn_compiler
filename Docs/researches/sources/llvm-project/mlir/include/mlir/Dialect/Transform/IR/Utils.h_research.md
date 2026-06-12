# Research: sources/llvm-project/mlir/include/mlir/Dialect/Transform/IR/Utils.h

## Purpose
Declares internal utilities for Transform dialect symbol-library handling and recursion checks.

## Important APIs/data structures
`mergeSymbolsInto(Operation *target, OwningOpRef<Operation *> other)` merges symbol-table contents, moving operations from `other` into `target`. `verifyNoRecursionInCallGraph(Operation *root)` validates that transform callable symbols do not recursively call one another.

## Control flow
The functions are declarations only. Intended flow is: parse or load an auxiliary transform module, merge its symbols into the active transform module, then verify the resulting call graph before interpretation.

## Dependencies
Uses MLIR `Operation`, `OwningOpRef`, `LogicalResult`, and diagnostics. The comments specify dependence on the `SymbolTable` trait and `SymbolOpInterface` collision behavior.

## Integration points
Used by transform interpreter/library assembly code to link named sequences and shared transform definitions into a module before execution.

## Risks
Merging moves symbols out of `other`, leaving it potentially unverifiable. Public symbol collisions are constrained and private symbols may be renamed, so callers must not assume original private names survive. Missing recursion detection would risk infinite transform dispatch.

## Test/build signals
Build signal is successful linkage against the implementation. Tests should cover private renaming, public collision diagnostics, external symbol collision handling, and recursive `transform.include` or named-sequence call graphs.
