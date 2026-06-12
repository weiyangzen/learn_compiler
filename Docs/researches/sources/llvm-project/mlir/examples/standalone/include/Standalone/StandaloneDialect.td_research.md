# Research: sources/llvm-project/mlir/examples/standalone/include/Standalone/StandaloneDialect.td

## Purpose
Defines the standalone MLIR dialect metadata and base operation class for tablegen.

## Important APIs/Data Structures
`Standalone_Dialect` with name `standalone`, C++ namespace `::mlir::standalone`, default type parser/printer, and extra declaration `registerTypes`; template `Standalone_Op`.

## Control Flow
Tablegen consumes this dialect definition to emit dialect declarations/definitions and uses the base op class as the parent for concrete operations.

## Dependencies
Depends on `mlir/IR/OpBase.td`.

## Integration Points
Included by `StandaloneTypes.td` and indirectly by operation definitions, then consumed by CMake's `add_mlir_dialect`.

## Risks
Dialect name, namespace, and generated include names must stay aligned with C++ code and C API registration.

## Test/Build Signals
Generated dialect `.inc` files and successful parsing/printing of `standalone` IR.
