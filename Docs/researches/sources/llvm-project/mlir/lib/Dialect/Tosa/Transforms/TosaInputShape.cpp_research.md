# Research: sources/llvm-project/mlir/lib/Dialect/Tosa/Transforms/TosaInputShape.cpp

## Purpose
Implements a pass that replaces dynamic or partially dynamic function input tensor shapes with user-provided static shapes. It validates that requested shapes are compatible with existing static dimensions.

## Important APIs/data structures
- `IdxAndShape` stores an argument index and requested shape vector.
- `parseInputShape` parses strings like `arg0:5x10`.
- `parseInputShapes` parses all command-line shape arguments.
- `TosaInputShape` is the generated `func::FuncOp` pass adapter.

## Control Flow
The pass parses all configured `args`, computes replacement tensor types for entry block arguments, updates the entry block types, recomputes function input types, derives result types from the return terminator when available, and updates the function signature.

## Dependencies
Depends on `func::FuncOp`, TOSA pass declarations, tensor type cloning, and MLIR `verifyCompatibleShape`. It uses `UnknownLoc` for parser diagnostics because inputs are command-line strings rather than IR locations.

## Integration Points
This pass is useful before shape inference or validation when test inputs or deployment contracts provide concrete input dimensions. The factory `createTosaInputShapePass` allows pipelines to construct it with explicit string arguments.

## Risks
Parsing rejects non-positive dimensions and malformed argument strings. The pass returns early without `signalPassFailure` if argument parsing fails, which may affect pipeline error propagation. Duplicate argument indices are applied in order and the last function-signature update wins.

## Test/build signals
Tests should cover valid static overrides, incompatible static dimensions, invalid argument index, non-tensor function arguments, malformed strings, return-type recomputation from `func.return`, and unchanged results for functions without a return terminator.
