# Research: sources/llvm-project/mlir/lib/Dialect/Complex/IR/CMakeLists.txt

## Purpose
This CMake file defines the `MLIRComplexDialect` dialect library from the Complex dialect operation and dialect implementation sources.

## Important APIs/data structures
It uses `add_mlir_dialect_library(MLIRComplexDialect ...)` with sources `ComplexOps.cpp` and `ComplexDialect.cpp`. It declares additional header roots, generated dependencies `MLIRComplexOpsIncGen` and `MLIRComplexAttributesIncGen`, and public library dependencies.

## Control Flow
CMake registers the two C++ implementation files, ensures generated op/attribute include files are available first, and links the dialect library against Arith, the common dialect library, InferTypeOpInterface, and IR support.

## Dependencies
Direct public dependencies are `MLIRArithDialect`, `MLIRDialect`, `MLIRInferTypeOpInterface`, and `MLIRIR`. Generated TableGen dependencies provide operation, dialect, and attribute declarations used by the C++ files.

## Integration Points
This library is consumed by MLIR tools and downstream dialects that need `complex` operations, constants, attributes, or conversions. It also declares promised LLVM conversion support in the dialect implementation.

## Risks
Missing generated dependencies would break includes such as `ComplexOps.cpp.inc` or `ComplexAttributes.cpp.inc`. Removing `MLIRArithDialect` would break folding/materialization paths that delegate to arithmetic constants or bitcasts.

## Test/build signals
Build should generate Complex op and attribute includes before compiling. Dialect parser/printer, folding, and canonicalization tests indirectly validate this library target.
