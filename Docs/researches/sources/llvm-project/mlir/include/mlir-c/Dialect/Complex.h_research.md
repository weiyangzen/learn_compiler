# Research: sources/llvm-project/mlir/include/mlir-c/Dialect/Complex.h

## Purpose
This header declares C registration and attribute APIs for the Complex dialect.

## Important APIs/Data Structures
It registers `Complex`/`complex` and exposes complex attributes through `mlirAttributeIsAComplex`, double-based constructors including a checked constructor, real/imaginary value accessors, and a type ID query.

## Control Flow
C clients register/load the dialect, create complex attributes for a given type and real/imaginary values, optionally use checked construction for diagnostics, and read values back as doubles.

## Dependencies
Dependencies are `mlir-c/IR.h` and `mlir-c/Support.h`.

## Integration Points
It integrates Complex dialect attributes into generic C attribute workflows and diagnostic-aware checked construction.

## Risks
Risks include using an invalid type for complex attribute construction, precision loss through double accessors, and calling accessors on non-complex attributes.

## Test/Build Signals
Build signals are exported attribute declarations and successful dialect-registration macro expansion.
