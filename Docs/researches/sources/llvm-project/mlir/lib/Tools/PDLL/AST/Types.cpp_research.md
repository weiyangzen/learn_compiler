# Research: sources/llvm-project/mlir/lib/Tools/PDLL/AST/Types.cpp

## Purpose
This file implements PDLL AST type uniquing, type IDs, type refinement, and constructors/accessors for each PDLL AST type wrapper.

## Important APIs/data structures
It defines explicit MLIR type IDs for all AST type storage classes. Public APIs include `Type::getTypeID`, `Type::refineWith`, singleton `get` methods for primitive PDLL types, `OperationType::get`, `RangeType::get`, `TypeRangeType::get`, `ValueRangeType::get`, and `TupleType::get`.

## Control Flow
Type construction delegates to the context's type uniquer. Singleton types require no parameters. Parametric types pass operation name/ODS pointer, element type, or tuple element arrays to storage. `refineWith` currently refines operation types when one side is generic and the other has a non-conflicting name.

## Dependencies
The file depends on AST type and context headers, ODS operation declarations through operation type storage, and MLIR/LLVM casting utilities.

## Integration Points
Parser semantic analysis uses these types to model PDLL expressions and variables. Code generation maps them to PDL IR types or C++ native types. ODS-aware operation types connect parsed PDLL operation names to generated native classes and result metadata.

## Risks
`refineWith` is intentionally narrow; non-operation type refinement currently returns null unless types are equal. Tuple construction asserts that names and types have matching lengths. New type storage classes need explicit type IDs and context registration.

## Test/build signals
Build signal is `MLIRPDLLAST` compilation. Functional signals include tests for operation type compatibility, range classification, tuple element preservation, and canonical uniqueness of repeated type construction.
