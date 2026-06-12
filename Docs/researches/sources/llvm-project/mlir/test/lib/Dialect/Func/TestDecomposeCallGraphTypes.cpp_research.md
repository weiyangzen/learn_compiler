# Research: sources/llvm-project/mlir/test/lib/Dialect/Func/TestDecomposeCallGraphTypes.cpp

## Purpose
Tests Func dialect call-graph type decomposition by decomposing tuple-like test types across function calls and returns.

## Important APIs/Data Structures
- Helpers `buildDecomposeTuple` and `buildMakeTupleOp` lower and rebuild test tuple values.
- `populateCallOpTypeConversionPattern` and `populateReturnOpTypeConversionPattern` apply Func conversion hooks.
- `TestDecomposeCallGraphTypes` drives dialect conversion.

## Control Flow
The pass configures a type converter for tuple decomposition, installs call and return conversion patterns plus materializations, and applies partial conversion to function-level IR. It rewrites call graph boundary types while preserving value semantics through test ops.

## Dependencies
- TestDialect/TestOps, Func IR and FuncConversions, Builders, Pass support, and DialectConversion.

## Integration Points
- Registered by `registerTestDecomposeCallGraphTypes()`.
- Built in `MLIRFuncTestPasses` with Func transforms and transform utilities.

## Risks
- Type decomposition must stay consistent between calls, returns, and materializations; mismatches produce invalid call graph IR.
- The pass is test-dialect-specific and not a generic tuple lowering.

## Test/Build Signals
Expected signal is function signatures and call/return operands decomposed according to the converter.
