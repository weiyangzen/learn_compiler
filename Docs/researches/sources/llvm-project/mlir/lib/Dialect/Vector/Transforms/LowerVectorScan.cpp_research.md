# Research: sources/llvm-project/mlir/lib/Dialect/Vector/Transforms/LowerVectorScan.cpp

## Purpose
This file lowers `vector.scan` into explicit arithmetic reductions over slices, producing both the scanned vector result and the final reduction value.

## Important APIs/data structures
The helper `isValidKind` checks whether a `vector::CombiningKind` is valid for integer/index or floating element types. The main pattern is `ScanToArithOps`, registered through `populateVectorScanLoweringPatterns`. It uses `vector::ExtractStridedSliceOp`, `vector::InsertStridedSliceOp`, `vector::ShapeCastOp`, `vector::BroadcastOp`, and `vector::makeArithReduction`.

## Control Flow
The pattern validates the combining kind and rejects scalable reduction dimensions. It initializes a zero result vector, then iterates the fixed reduction dimension. For each position, it extracts a unit slice, selects either the input/initial value for the first iteration or combines with the previous output/input depending on inclusive mode, inserts the output slice, and tracks the last values. At the end it shape-casts or broadcasts the last output to the initial-value type and replaces the scan with `{result, reduction}`.

## Dependencies
Dependencies include Arith, MemRef, indexing utilities, Vector IR, Vector lowering declarations, Vector utilities, builtin types, pattern rewriting, and type utilities.

## Integration Points
This pattern is installed by Vector lowering pipelines and Transform dialect `ApplyLowerScanPatternsOp`. It converts scan semantics into operations consumed by lower-level vector and arithmetic lowering.

## Risks
The implementation unrolls the reduction dimension explicitly and rejects scalable reduction dimensions. The combining-kind validation must align with `makeArithReduction`; unsupported kind/type combinations fail. The reduction result path has special handling for 0-D initial values because shape-cast cannot handle them directly.

## Test/build signals
Tests should cover inclusive and exclusive scans, integer and float combining kinds, invalid kind/type rejection, 0-D initial values, higher-rank slicing, and scalable-dimension failure.
