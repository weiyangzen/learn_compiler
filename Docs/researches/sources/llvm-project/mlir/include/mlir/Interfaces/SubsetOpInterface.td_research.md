# Research: sources/llvm-project/mlir/include/mlir/Interfaces/SubsetOpInterface.td

## Purpose
This TableGen file defines MLIR operation interfaces for ops that access subsets of tensor values. It separates common subset reasoning from two concrete flavors: extraction operations that read a subset from a tensor, and insertion operations that overwrite a subset of a destination tensor and return the updated tensor.

## Important APIs/Data Structures
- `SubsetOpInterface` is the shared interface. It exposes `operatesOnEquivalentSubset`, `operatesOnDisjointSubset`, and the optional `getAccessedHyperrectangularSlice`.
- `SubsetExtractionOpInterface` requires `getSourceOperand` and supplies a `getResult` helper for single-result extraction ops.
- `SubsetInsertionOpInterface` requires `getSourceOperand`, can default `getDestinationOperand` and `getUpdatedDestination` for destination-style ops, and adds `isEquivalentSubset`, `buildSubsetExtraction`, and `getValuesNeededToBuildSubsetExtraction`.
- `HyperrectangularSlice` is referenced as the common representation for offset/size/stride subset access.

## Control Flow
The generated interface methods dispatch from generic interface calls to per-op implementations. If an op implements `getAccessedHyperrectangularSlice`, the default equivalence/disjointness methods delegate to detail helpers that compare slice descriptions. Verifiers call `verifySubsetOpInterface`, `verifySubsetExtractionOpInterface`, and related insertion verification hooks in generated C++.

## Dependencies
The file includes `mlir/IR/OpBase.td` and relies on C++ helpers in the `::mlir::detail` namespace. It conceptually depends on destination-style op semantics for insertion defaults and on `ValueBoundsOpInterface.h` for the hyperrectangular slice type used by the default comparison path.

## Integration Points
Tensor dialect ops such as `tensor.extract_slice` and `tensor.insert_slice` can implement these interfaces to describe their touched tensor region. One-Shot Bufferize can use `SubsetInsertionOpInterface::isEquivalentSubset` to avoid false read-after-write conflicts when inserts and extracts address equivalent tensor subsets. Transformations can call `buildSubsetExtraction` to materialize the destination subset needed by an insertion op.

## Risks
Default subset comparison only works when a hyperrectangular slice can be obtained; non-rectangular subset ops must provide precise custom equivalence and disjointness logic. Incorrect `equivalenceFn` behavior can make distinct tensor values appear interchangeable. `buildSubsetExtraction` must report all needed SSA values or callers may choose invalid insertion points.

## Test/Build Signals
Build coverage comes from ODS interface generation for this `.td` file and consumers including the generated `SubsetOpInterface.h.inc`. Useful tests are verifier tests for malformed extraction/insertion ops, bufferization tests for equivalent/disjoint subsets, and canonicalization tests that use `buildSubsetExtraction` with dynamic offsets.
