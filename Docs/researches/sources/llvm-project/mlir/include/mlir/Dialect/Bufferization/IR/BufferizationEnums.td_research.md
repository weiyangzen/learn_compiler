# Research: sources/llvm-project/mlir/include/mlir/Dialect/Bufferization/IR/BufferizationEnums.td

## Purpose
Defines small Bufferization enum attributes used by passes and transform ops.

## Important APIs/Data Structures
`LayoutMapOption` and related enum cases describe layout map choices such as inferring, fully dynamic, or identity layout maps.

## Control Flow
TableGen emits C++ enum classes, string conversion helpers, and attribute parsing/printing support. Bufferization options and transform ops use the generated enum values.

## Dependencies
It relies on MLIR enum attribute TableGen support through included ODS infrastructure.

## Integration Points
Included by Bufferization interfaces and transform op definitions that expose layout behavior to APIs or IR attributes.

## Risks
Enum string names are user-facing in pass options or transform IR; changing them can break tests and saved transform scripts.

## Test/Build Signals
Generated `BufferizationEnums.h.inc` and parser/printer tests for attributes using these enum cases validate it.
