# Research: sources/llvm-project/mlir/include/mlir/Dialect/Transform/IR/TransformAttrs.h

## Purpose
Declares generated C++ attribute classes and enums for the Transform dialect.

## Important APIs/Data Structures
The file includes MLIR attribute headers, `<cstdint>`, `<optional>`, generated `TransformDialectEnums.h.inc`, and generated attribute classes through `GET_ATTRDEF_CLASSES` and `TransformAttrs.h.inc`.

## Control Flow
There is no manual runtime flow. Including the header makes generated enum and attribute class declarations available to Transform dialect operations and clients.

## Dependencies
Depends on generated files from `TransformAttrs.td`, especially enum declarations and attrdef declarations. Also depends on core MLIR attribute types.

## Integration Points
`TransformOps.h` includes this file so operations can use attributes such as failure propagation mode and parameter operand references. The Transform dialect registers and parses these attributes through dialect and extension infrastructure.

## Risks
Generated include names must match CMake generation. Attribute definitions in `.td` must remain synchronized with parser/printer support in the dialect. Because enums are used in pass/control semantics, changes can affect bytecode, textual IR, and transform interpreter behavior.

## Test/Build Signals
Signals include successful compile of generated attribute declarations and parser/printer tests for Transform dialect attributes.
