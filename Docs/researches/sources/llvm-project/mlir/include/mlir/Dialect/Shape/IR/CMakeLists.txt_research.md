# Research: sources/llvm-project/mlir/include/mlir/Dialect/Shape/IR/CMakeLists.txt

## Purpose
Configures Shape dialect operation and dialect documentation generation from Shape TableGen definitions.

## Important APIs/data structures
- `add_mlir_dialect(ShapeOps shape)` produces generated operation, dialect, and type include files.
- `add_mlir_doc(ShapeOps ShapeDialectOps Dialects/ -gen-dialect-doc)` generates dialect docs.

## Control flow
CMake invokes MLIR TableGen for the Shape dialect based on `ShapeOps.td` and associated includes.

## Dependencies
Depends on MLIR dialect-generation macros and the `ShapeOps.td`/`ShapeBase.td` files.

## Integration points
Generated files are included by `Shape.h` and used by Shape dialect implementation and pass code.

## Risks
The generated filenames must match include directives in `Shape.h`. Documentation generation also depends on TableGen definitions remaining parseable.

## Test/build signals
Build success for `ShapeOps.h.inc`, `ShapeOps.cpp.inc`, `ShapeOpsDialect.h.inc`, and type definition includes confirms the configuration.
