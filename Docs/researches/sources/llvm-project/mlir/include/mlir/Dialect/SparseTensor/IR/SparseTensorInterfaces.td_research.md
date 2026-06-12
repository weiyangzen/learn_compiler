# Research: sources/llvm-project/mlir/include/mlir/Dialect/SparseTensor/IR/SparseTensorInterfaces.td

## Purpose
Defines the SparseTensor operation interface for operations that produce unordered intermediate sparse results requiring an extra sort.

## Important APIs/data structures
- `StageWithSortSparseOpInterface` generates `StageWithSortSparseOp`.
- `needsExtraSort()` reports whether the operation requires sorting for final ordered output.
- `stageWithSort(PatternRewriter &, Value &tmpBuf)` stages the operation and returns a logical result, defaulting to `detail::stageWithSortImpl`.

## Control flow
Sparse rewrite passes query `needsExtraSort`; if true, they call `stageWithSort` to rewrite the operation through an unordered temporary buffer and a final sorting step.

## Dependencies
Depends on `mlir/IR/OpBase.td` and the C++ helper declaration in `SparseTensorInterfaces.h`.

## Integration points
Used by SparseTensor ops such as conversions or concatenations where direct ordered output is not naturally produced.

## Risks
Incorrect `needsExtraSort` results can skip required sorting or add unnecessary work. Default staging must match each implementing op's semantics or be overridden.

## Test/build signals
Interface TableGen generation and compilation validate method signatures. Functional tests should include conversion/concatenation cases requiring and not requiring extra sort.
