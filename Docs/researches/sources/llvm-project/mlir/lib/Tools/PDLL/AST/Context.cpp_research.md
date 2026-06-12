# Research: sources/llvm-project/mlir/lib/Tools/PDLL/AST/Context.cpp

## Purpose
This file initializes the PDLL AST context by registering all AST type storage classes with the context's type uniquer.

## Important APIs/data structures
The key API is `ast::Context::Context(ods::Context &)`. It stores an ODS context reference and registers singleton storages for `AttributeType`, `ConstraintType`, `RewriteType`, `TypeType`, and `ValueType`, plus parametric storages for `OperationType`, `RangeType`, and `TupleType`.

## Control Flow
Construction performs a straight-line registration sequence. Once registered, later calls in `Types.cpp` can ask the type uniquer to produce canonical singleton or parametric type instances.

## Dependencies
The file depends on `mlir/Tools/PDLL/AST/Context.h`, `Types.h`, and the ODS context type supplied by the caller.

## Integration Points
Parser and semantic phases need this context to allocate AST nodes and unique PDLL types. Code generation later reads the context's ODS metadata for operation-aware lowering.

## Risks
All storage kinds must be registered before type creation. Adding a new AST type without updating this constructor would make `Type::get` paths fail or assert in the type uniquer.

## Test/build signals
Build signal is `MLIRPDLLAST` compilation. Functional signals include parser tests that create all PDLL type forms, especially operation, range, and tuple types that require parametric storage registration.
