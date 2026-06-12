# Research: sources/llvm-project/mlir/lib/Dialect/Tosa/Transforms/TosaNarrowTypes.cpp

## Purpose
Implements two TOSA type-narrowing passes: `i64` to `i32` and `f64` to `f32`. The shared conversion engine rewrites tensor element types, scalar and dense attributes, resource-backed constants, selected TOSA ops, optional function boundaries, and materialization casts.

## Important APIs/data structures
- `TosaNarrowKind` selects integer or float narrowing behavior.
- Kind-specific helpers detect and convert source element types.
- `tryConvertScalarAttribute`, `convertDenseIntElementsAttr`, `convertDenseFPElementsAttr`, and `convertDenseResourceElementsAttr` keep attributes in sync with converted types.
- `ConvertGenericOp`, `ConvertTypedOp`, and checked patterns for `CastOp`, `ArgMaxOp`, and `ClampOp` implement conversion rewrites.
- `runTosaNarrowing` configures the `TypeConverter`, `ConversionTarget`, and rewrite patterns.

## Control Flow
The shared runner installs identity and narrowing conversions for scalar, ranked tensor, and unranked tensor types. It registers source/target materialization using `tosa.cast`, attribute conversions, legalizes TOSA ops dynamically, optionally legalizes function signatures, and runs full dialect conversion. Conservative mode rewrites a curated set of ops with bounds checks; aggressive mode uses a generic TOSA op converter and allows lossy constant narrowing.

## Dependencies
Depends on MLIR dialect conversion, TOSA ops, function conversion helpers, verifier headers, resource blob management, and TOSA dense resource helpers. It uses LLVM `APInt`, `APFloat`, and standard numeric limits for loss checks.

## Integration Points
Used when downstream backends or TOSA profiles do not support 64-bit element types. It integrates with function-boundary conversion when requested and with resource-backed constants by updating the existing raw resource handle.

## Risks
Aggressive mode can silently clamp or round values. Resource conversion updates the blob manager under the existing handle key, which can affect all users of that resource. Conservative mode intentionally leaves many ops illegal if it cannot prove safety, so pass failure may be expected on unsupported graphs.

## Test/build signals
Tests should cover safe and lossy constants, dense resource constants, cast precision checks, `argmax` axis-bound checks, clamp bounds, conservative unsupported ops, aggressive generic rewrites, nested regions in `if`/`while`, and optional function boundary conversion.
