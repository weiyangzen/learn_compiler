# Research: sources/llvm-project/mlir/unittests/TableGen/enums.td

## Purpose
`enums.td` provides TableGen enum definitions used to generate code tested by `EnumsGenTest.cpp`.

## Important APIs and Data Structures
`I32EnumAttrCase`, `I32EnumAttr`, bit enum cases, bit enum groups, 64-bit bit enum cases, pretty/custom symbol names, and enum attribute definitions.

## Control Flow
TableGen consumes these definitions to emit enum declarations, stringify/symbolize functions, bit operators, dense-map helpers, and enum-backed attribute classes. The file defines string enum cases, integer enum cases, bit enum values with and without none, grouped bit enums, large-bit positions, and custom pretty symbols.

## Dependencies
Depends on MLIR TableGen enum/attribute classes available to the TableGen invocation configured in the local CMake file.

## Integration Points
The file is a fixture for generated enum tests and mirrors patterns used by real dialect enum attributes.

## Risks
Changing symbolic names, bit assignments, or grouping alters generated API behavior and expected test output. Large bit positions stress underlying integer width handling.

## Test and Build Signals
Successful generation of `EnumsGenTest.h.inc`/`.cpp.inc` and passing `EnumsGenTest.*` are the validation signals.
