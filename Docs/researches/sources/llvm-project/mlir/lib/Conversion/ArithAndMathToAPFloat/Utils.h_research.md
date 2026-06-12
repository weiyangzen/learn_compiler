# Research: sources/llvm-project/mlir/lib/Conversion/ArithAndMathToAPFloat/Utils.h

## Purpose

This header declares shared helper functions for the APFloat conversion implementations. It is the local interface between the arith and math conversion files and their utility implementation.

## Important APIs/data structures

- `Value getAPFloatSemanticsValue(OpBuilder &, Location, FloatType)` declares semantics-code materialization for APFloat runtime calls.
- `Value forEachScalarValue(RewriterBase &, Location, Value, Value, Type, llvm::function_ref<Value(Value, Value, Type)>)` declares scalar/vector elementwise callback application.
- `LogicalResult checkPreconditions(RewriterBase &, Operation *)` declares common operation type validation.
- Forward declarations for `Value`, `OpBuilder`, `Location`, and `FloatType` keep the header narrow.

## Control Flow

This header has no executable control flow. It exposes declarations guarded by `MLIR_CONVERSION_ARITHANDMATHTOAPFLOAT_UTILS_H_` and includes Vector ops and pattern matching so callers have the required MLIR types.

## Dependencies

The header depends on `mlir/Dialect/Vector/IR/VectorOps.h` and `mlir/IR/PatternMatch.h`. It also relies on LLVM's `function_ref` through included MLIR/LLVM headers.

## Integration Points

`ArithToAPFloat.cpp` and `MathToAPFloat.cpp` include this header to share runtime-call setup logic and validation. The declarations are in namespace `mlir`, so they are available to both conversion implementations without an extra helper namespace.

## Risks

- Because helpers live directly in namespace `mlir`, names should remain specific enough to avoid collisions.
- Signature changes require coordinated updates in both APFloat conversion source files and the utility implementation.
- The callback contract for `forEachScalarValue` expects callers to handle optional empty second operands.

## Test/build signals

The header is validated by compiling `MLIRArithAndMathToAPFloatUtils`, `MLIRArithToAPFloat`, and `MLIRMathToAPFloat`. Functional signals come from APFloat conversion tests exercising scalarization and precondition handling.
