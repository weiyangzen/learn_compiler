# Research: sources/llvm-project/mlir/lib/Conversion/ArithAndMathToAPFloat/Utils.cpp

## Purpose

This file implements shared helpers used by both Arith-to-APFloat and Math-to-APFloat conversions. It provides APFloat semantics constants, vector scalarization, and common type precondition checks.

## Important APIs/data structures

- `getAPFloatSemanticsValue` converts an MLIR `FloatType` semantics object into the LLVM APFloat enum value and materializes it as an i32 constant.
- `forEachScalarValue` applies a callback either directly to scalar operands or elementwise to vector operands, rebuilding vector results.
- `checkPreconditions` validates that all operands and results are integers/floats or vectors thereof and that scalar element bit widths do not exceed 64.

## Control Flow

`getAPFloatSemanticsValue` calls `llvm::APFloatBase::SemanticsToEnum` and creates an `arith::ConstantOp`.

`forEachScalarValue` detects whether `operand1` is a vector. If it is scalar, it calls the callback once. If it is a vector, it optionally decomposes `operand2` with `vector::ToElementsOp`, supplies empty values when no second operand exists, invokes the callback for each element pair using the vector result element type, and returns a `vector::FromElementsOp`.

`checkPreconditions` iterates over the concatenated operands and results of an operation. For vector values it checks the element type. It emits pattern match failures for unsupported non-int/float types or bit widths above 64.

## Dependencies

The implementation depends on Arith constants, Vector element extraction/reconstruction ops, MLIR builders, builtin type interfaces, locations, pattern rewriting, values, and LLVM APFloat semantics.

## Integration Points

The conversion patterns in `ArithToAPFloat.cpp` and `MathToAPFloat.cpp` call these helpers before generating runtime calls. The helpers centralize the scalar/vector behavior so both conversion passes produce matching vector lowering shapes.

## Risks

- `forEachScalarValue` assumes vector operands have matching vector types when a second operand is present; this is asserted rather than diagnosed.
- Rebuilding vectors with `results.front()` assumes vectors have at least one element.
- The precondition check allows integers because arith integer/float conversion ops can involve integer operands/results, but individual patterns must still cast the expected types correctly.

## Test/build signals

The build target is `MLIRArithAndMathToAPFloatUtils`. Tests indirectly validate this file through arith/math APFloat conversion tests for scalar and vector operations, unsupported type diagnostics, and bit-width rejection.
