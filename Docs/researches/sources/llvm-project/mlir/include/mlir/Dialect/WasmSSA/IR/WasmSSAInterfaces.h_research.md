# Research: sources/llvm-project/mlir/include/mlir/Dialect/WasmSSA/IR/WasmSSAInterfaces.h

## Purpose
This header declares C++ support for WasmSSA operation interfaces and native traits. It provides verifier hooks used by TableGen interfaces and includes generated interface declarations.

## Important APIs/Data Structures
The `mlir::wasmssa::detail` namespace declares verifiers for constant-expression, label-branching, label-level terminator, and label-level scope rules. `ConstantExprOpTrait` marks operations valid as constant expressions in any context. `ConstantExpressionInitializerOpTrait` verifies operations that need a constant-expression initializer by calling `verifyConstantExpressionInterface`.

## Control Flow
The only inline flow is trait verification: `ConstantExpressionInitializerOpTrait::verifyTrait` delegates to the detail verifier. `verifyLabelLevelInterfaceIsTerminator` uses a compile-time `static_assert` that an op with the label-level interface also has the `IsTerminator` trait.

## Dependencies
The header includes built-in attributes and op definition support, then includes generated `WasmSSAInterfaces.h.inc`. It depends on MLIR `Operation`, `LogicalResult`, and op trait infrastructure.

## Integration Points
`WasmSSAInterfaces.td` references these C++ verifier functions and native traits. `WasmSSA.h` includes this header before generated op classes so interface methods and traits are available.

## Risks
Verifier declarations here must match definitions elsewhere. Label-level verification combines compile-time trait checks and runtime scope checks; mismatches between TableGen traits and C++ verifier assumptions can produce compile failures or invalid control-flow acceptance.

## Test/Build Signals
Build should compile generated interface declarations against these verifier declarations. Tests should cover constant-expression initializer validation, branch target level validation, and enforcement that label-level ops are terminators.
