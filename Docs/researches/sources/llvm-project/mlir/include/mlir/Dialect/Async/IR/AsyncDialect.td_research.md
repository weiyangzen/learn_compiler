# Research: sources/llvm-project/mlir/include/mlir/Dialect/Async/IR/AsyncDialect.td

## Purpose
Defines the Async dialect metadata for MLIR ODS.

## Important APIs/Data Structures
`AsyncDialect` sets the dialect name, C++ namespace, summary, description, and dependent generated artifacts for async operations and types.

## Control Flow
TableGen consumes this dialect definition while generating dialect classes, operation classes, documentation, and type parsing/printing hooks.

## Dependencies
It includes `mlir/IR/OpBase.td` and is referenced by async op and type TableGen files.

## Integration Points
Both `AsyncOps.td` and `AsyncTypes.td` attach their definitions to this dialect, making it the root ODS declaration for all async IR.

## Risks
Changing the dialect namespace or mnemonic affects textual IR compatibility and generated C++ namespaces. Documentation in this file should remain aligned with the op/type set.

## Test/Build Signals
Generated `AsyncOpsDialect.h.inc`, dialect documentation, and parser/printer tests for the `async` namespace validate it.
