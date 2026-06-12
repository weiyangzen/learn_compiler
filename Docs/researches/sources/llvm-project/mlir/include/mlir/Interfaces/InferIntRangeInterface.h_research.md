# Research: sources/llvm-project/mlir/include/mlir/Interfaces/InferIntRangeInterface.h

## Purpose
This header defines C++ range lattice types and helper callbacks for scalar integer range inference, then includes the generated operation interface declarations. It is the data model used by integer range dataflow analyses.

## Important APIs/Data Structures
`ConstantIntRanges` stores inclusive unsigned and signed min/max bounds with constructors for max range, constants, signed ranges, unsigned ranges, union, intersection, and constant extraction. `IntegerValueRange` wraps optional range state and defines `join`. Callback types include `SetIntRangeFn`, `SetIntLatticeFn`, and `GetIntRangeFn`. `getIntValueRanges` collects ranges for `OpFoldResult` values.

## Control Flow
Analysis propagates `IntegerValueRange` facts through operations. Interface implementations set result facts, while helper defaults bridge between plain `ConstantIntRanges` callbacks and optional lattice callbacks. Joins union signed and unsigned bounds separately across control-flow paths.

## Dependencies
The header includes `mlir/IR/OpDefinition.h` and `<optional>`, and relies on `APInt`, MLIR `Value`, `Type`, `OpFoldResult`, and LLVM function references. It includes the generated `InferIntRangeInterface.h.inc` after defining support types.

## Integration Points
Range analyses, shape analyses, bounds reasoning, and canonicalization can use these APIs to query operation-specific integer bounds. `InferStridedMetadataInterface` depends on this header for `ConstantIntRanges` and `GetIntRangeFn`.

## Risks
Bounds are represented for both signed and unsigned interpretations; using the wrong side of the range can make transformations unsound. Non-integer values use bitwidth 0 and must be handled carefully. Implementations that do not set all result values can leave analysis facts incomplete.

## Test/Build Signals
Tests should cover max/constant/signed/unsigned constructors, range union/intersection, constant extraction, join behavior with uninitialized values, and default method bridging between optional and non-optional callbacks. Build success requires generated interface code.
