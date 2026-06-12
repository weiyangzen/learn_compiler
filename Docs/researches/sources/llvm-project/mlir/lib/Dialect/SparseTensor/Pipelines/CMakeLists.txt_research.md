# Research: sources/llvm-project/mlir/lib/Dialect/SparseTensor/Pipelines/CMakeLists.txt

## Purpose

This CMake file defines the `MLIRSparseTensorPipelines` dialect library target. It builds the sparse tensor pipeline registration implementation and declares the MLIR libraries required by the sparsifier pipeline.

## Important APIs/data structures

- `add_mlir_dialect_library(MLIRSparseTensorPipelines ...)` creates the library target.
- `SparseTensorPipelines.cpp` is the only source in this target.
- `ADDITIONAL_HEADER_DIRS` points to the sparse tensor include directory.
- `LINK_LIBS PUBLIC` lists required transform, conversion, pass, dialect, and sparse tensor libraries.

## Control Flow

At build-configuration time, CMake creates a library that compiles `SparseTensorPipelines.cpp` and links it against all pass constructors used by `buildSparsifier()`. The public link list propagates dependencies to targets that consume sparse tensor pipeline registration.

## Dependencies

The target depends on MLIR arith, affine-to-standard, bufferization, complex, func, GPU/NVVM, linalg, math, memref, pass infrastructure, reconcile unrealized casts, SCF, sparse tensor dialect/transforms, tensor, UB-to-LLVM, vector-to-LLVM, and vector transforms libraries.

## Integration Points

Tools or libraries that register sparse tensor pipelines link this target to get `registerSparseTensorPipelines()` and the `"sparsifier"` pass pipeline. The dependency list must match includes and pass factory calls in `SparseTensorPipelines.cpp`.

## Risks

Missing a link dependency can compile in some monolithic builds but fail in shared or component builds. Over-linking increases dependency surface but is often necessary because the pipeline conditionally constructs GPU and LLVM lowering passes.

## Test/build signals

The main signal is successful CMake configuration and linking of tools that include sparse tensor pipelines. Pipeline registration tests that invoke `--pass-pipeline='builtin.module(sparsifier...)'` also validate this target indirectly.
