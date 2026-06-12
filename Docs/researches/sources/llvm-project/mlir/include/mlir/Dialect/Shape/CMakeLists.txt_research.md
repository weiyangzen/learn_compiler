# Research: sources/llvm-project/mlir/include/mlir/Dialect/Shape/CMakeLists.txt

## Purpose
Top-level CMake glue for the Shape dialect include tree.

## Important APIs/data structures
- Adds `IR` and `Transforms` subdirectories.
- `add_mlir_dialect(ShapeOps shape)` creates dialect TableGen targets.
- `add_mlir_doc(ShapeOps ShapeDialectOps Dialects/ -gen-dialect-doc)` emits dialect documentation.

## Control flow
CMake descends into IR and transform definitions, then configures dialect op generation and docs from the Shape operation definitions.

## Dependencies
Depends on MLIR CMake dialect macros and the Shape IR/Transforms subdirectories.

## Integration points
Provides generated Shape dialect headers, operation classes, and documentation used by Shape dialect libraries and tools.

## Risks
Target-name drift between `ShapeOps` and generated include uses can break builds. Omitting a subdirectory would remove generated or pass declarations.

## Test/build signals
Successful generation of Shape op classes and docs validates this file. Downstream compilation of `Shape.h` and transform passes is the practical build signal.
