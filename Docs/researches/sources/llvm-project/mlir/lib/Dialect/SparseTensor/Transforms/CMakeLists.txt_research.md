# Research: sources/llvm-project/mlir/lib/Dialect/SparseTensor/Transforms/CMakeLists.txt

## Purpose

This CMake file defines the `MLIRSparseTensorTransforms` library target. It gathers sparse tensor rewriting, conversion, codegen, sparsification, vectorization, GPU, storage-specifier, and utility sources into one transform library.

## Important APIs/data structures

- `add_mlir_dialect_library(MLIRSparseTensorTransforms ...)` creates the transform target.
- Sources include the files from this work item, `BufferizableOpInterfaceImpl.cpp` and `SparseAssembler.cpp`, plus many sparse tensor transform and utility implementation files.
- `DEPENDS MLIRSparseTensorPassIncGen` ensures generated pass declarations are available.
- `LINK_LIBS PUBLIC` lists required dialects, transform libraries, sparse tensor dialect/enums/utils, and core MLIR infrastructure.

## Control Flow

At build time, CMake compiles all listed sparse tensor transform sources into a single library. The generated pass include dependency must be ready before compilation. Link dependencies make pass factories, dialect operations, conversion helpers, and utility code available to clients.

## Dependencies

The target links arith, bufferization, complex, func, IR, LLVM dialect/common conversion, linalg, memref, pass, SCF, sparse tensor dialect/enums/utils, tensor, generic transforms, and vector dialect libraries.

## Integration Points

The sparsifier pipeline links against this library to construct sparse tensor passes. External tools use it to register and run sparse tensor transforms. The CMake source list determines which pass implementations are available in the library.

## Risks

Because this target aggregates many transforms, missing a source file can remove a pass factory or rewrite pattern while still allowing unrelated parts to build. Missing link libraries can cause component-build failures. The pass-incgen dependency must track TableGen pass declarations.

## Test/build signals

Signals include successful component/shared builds, pass registration tests, sparse tensor transform lit tests, and pipeline tests that instantiate passes from this library.
