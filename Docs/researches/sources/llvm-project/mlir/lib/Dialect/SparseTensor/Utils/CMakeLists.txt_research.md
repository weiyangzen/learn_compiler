# Research: sources/llvm-project/mlir/lib/Dialect/SparseTensor/Utils/CMakeLists.txt

## Purpose

This CMake file defines the `MLIRSparseTensorUtils` dialect utility library. In the listed subset, the library contains `Merger.cpp`, which implements sparse tensor expression and iteration-lattice utilities.

## Important APIs/data structures

- `add_mlir_dialect_library(MLIRSparseTensorUtils ...)` creates the build target.
- `Merger.cpp` is the only source file listed for this target in this file.
- `ADDITIONAL_HEADER_DIRS` points at the sparse tensor include directory.
- `LINK_LIBS PUBLIC` declares the public library dependencies needed by users of the utility target.

## Control Flow

CMake configures one MLIR dialect library target, attaches the sparse tensor header search path, and links its required MLIR components. There are no conditionals or generated-source steps in this file.

## Dependencies

The target publicly links `MLIRArithDialect`, `MLIRComplexDialect`, `MLIRIR`, `MLIRLinalgDialect`, and `MLIRSparseTensorEnums`. These match the operations and types used by `Merger.cpp`, including arithmetic, complex, linalg generic/yield handling, core IR classes, and sparse tensor enum definitions.

## Integration Points

Other sparse tensor lowering or transform targets can link `MLIRSparseTensorUtils` to access the merger implementation. Because dependencies are public, downstream targets inherit the dialect and IR libraries required by the merger APIs.

## Risks

Adding new source files or includes to sparse tensor utilities without updating this target can create unresolved symbols or missing include/link dependencies. Conversely, making dependencies private when exposed headers require them would break consumers.

## Test/build signals

A successful build of `MLIRSparseTensorUtils` is the primary signal. Link failures around arith, complex, linalg, sparse tensor enums, or MLIR IR symbols point back to this dependency list. The file does not define tests directly.
