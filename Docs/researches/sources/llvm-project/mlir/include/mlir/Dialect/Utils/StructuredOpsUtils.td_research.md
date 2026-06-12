# Research: sources/llvm-project/mlir/include/mlir/Dialect/Utils/StructuredOpsUtils.td

## Purpose
`StructuredOpsUtils.td` defines the shared TableGen enum for structured operation iterator types. It is the source for generated C++ enum declarations consumed by `StructuredOpsUtils.h` and related structured-op dialect code.

## Important APIs/Data Structures
The main definition is `IteratorType`, an `I32EnumAttr` named `"IteratorType"` with cases `parallel = 0` and `reduction = 1`. It disables specialized attribute generation with `genSpecializedAttr = 0` and places generated C++ symbols in `::mlir::utils`.

## Control Flow
There is no runtime control flow in this file. During the build, MLIR TableGen reads the enum definition and emits enum declarations/definitions and string conversion utilities into generated include files.

## Dependencies
The file includes `mlir/IR/OpBase.td` and `mlir/IR/EnumAttr.td`, which provide TableGen base classes for enum attributes and operation infrastructure.

## Integration Points
`StructuredOpsUtils.h` includes the generated `DialectUtilsEnums.h.inc`, which contains the enum type and utility functions derived from this file. Dialects that share structured iterator semantics can use `mlir::utils::IteratorType` rather than defining duplicate enums.

## Risks
Changing enum names, numeric values, or namespace would break textual IR compatibility and C++ users that compare iterator kinds. Adding new iterator kinds requires updates in consumers that currently assume only parallel and reduction semantics.

## Test/Build Signals
The primary build signal is successful TableGen generation of the dialect utility enum include. Tests that parse or print structured iterator attributes and transformations that compare iterator kinds provide behavioral coverage.
