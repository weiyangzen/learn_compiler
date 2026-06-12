# Research: sources/llvm-project/mlir/lib/Dialect/Affine/IR/InferIntRangeInterfaceImpls.cpp

## Purpose
`InferIntRangeInterfaceImpls.cpp` provides integer range inference for `AffineApplyOp`. It connects affine expressions to MLIR's generic integer range inference framework.

## Important APIs/data structures
- `AffineApplyOp::inferResultRanges` is the sole implementation in this file.
- `ConstantIntRanges` carries known ranges for each operand.
- `SetIntRangeFn` records the inferred range for the operation result.
- `inferAffineExpr` evaluates an `AffineExpr` over separate dimension and symbol range arrays.
- The relevant affine data structure is the single-result `AffineMap` attached to `affine.apply`.

## Control Flow
The method retrieves the affine map, splits incoming operand ranges into dimension ranges and symbol ranges according to `map.getNumDims()`, asserts that `affine.apply` has exactly one result expression, runs `inferAffineExpr` on that expression, and assigns the computed range to the `affine.apply` result.

## Dependencies
- `AffineOps.h` for `AffineApplyOp`.
- `InferIntRangeInterface.h` for the range inference interface types.
- `Interfaces/Utils/InferIntRangeCommon.h` for `inferAffineExpr`.
- Correct operand ordering from affine op parsing and verification: dims first, then symbols.

## Integration Points
- Integer range data-flow analyses can query affine.apply directly through the interface generated/declared for the op.
- The implementation reuses shared affine-expression range logic instead of duplicating expression semantics in the affine dialect.
- Other affine ops in this group do not implement range inference here; min/max, loops, and index transforms would need separate methods if range propagation is expanded.

## Risks
- The method relies on an assertion for the single-result invariant; malformed IR should be rejected by `AffineApplyOp::verify` before range inference runs.
- Range precision is limited by `inferAffineExpr`; unsupported expression forms or broad operand ranges can produce conservative results.
- Incorrect dim/symbol splitting would make range inference unsound, so the map input count and operand range count must stay aligned.

## Test/build signals
- Build coverage requires `MLIRInferIntRangeInterface` linked into `MLIRAffineDialect`.
- Range inference tests should cover affine.apply with dimensions, symbols, constants, addition, multiplication by constants, floor/ceil division, and modulo where supported by `inferAffineExpr`.
- Verifier or malformed-IR tests should ensure multi-result affine.apply maps do not reach this assertion in normal pipelines.
- Data-flow tests should confirm the result range is updated through `SetIntRangeFn` for index-typed affine.apply results.
