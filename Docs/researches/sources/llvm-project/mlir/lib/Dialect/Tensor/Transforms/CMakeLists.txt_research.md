# Research: sources/llvm-project/mlir/lib/Dialect/Tensor/Transforms/CMakeLists.txt

## Purpose

This CMake file defines the `MLIRTensorTransforms` library, which packages Tensor dialect transform patterns, bufferization interface models, runtime verification, and related utilities.

## Important APIs/data structures

- `add_mlir_dialect_library(MLIRTensorTransforms ...)` declares the target.
- Listed sources include `BufferizableOpInterfaceImpl.cpp`, `ConcatOpPatterns.cpp`, `DropRedundantRankExpansionPatterns.cpp`, empty/subset/reshape/rewrite/runtime/swap/independence transform files, and subset insertion interface implementation.
- Generated dependency: `MLIRTensorTransformsIncGen`.
- Public link libraries cover affine, arith, dialect utils, IR, linalg, memref, pass, runtime-verifiable interface, SCF, subset interface, Tensor dialect/utils, tiling, transforms, vector, and value-bounds.

## Control flow

CMake aggregates the Tensor transform implementation files into one dialect library, exposes the transform headers directory, enforces generated TableGen dependencies, and links the dialect/interface libraries required by the implementation files.

## Dependencies

Important direct dependencies include `MLIRTensorDialect`, `MLIRTensorUtils`, `MLIRBufferization`-adjacent pieces through source includes, `MLIRMemRefDialect`, `MLIRLinalgDialect`, `MLIRSCFDialect`, `MLIRTilingInterface`, `MLIRValueBoundsOpInterface`, `MLIRVectorDialect`, and affine/arith utilities.

## Integration points

- This library is linked by `MLIRTensorTransformOps`.
- It provides public pattern-population functions declared in Tensor transforms headers.
- It packages bufferization external models and subset insertion models for downstream pipelines.
- It is the build unit that makes Tensor rewrite patterns available to passes and transform dialect ops.

## Risks

- Missing a source file from this list can leave a declared Tensor transform function unresolved.
- Missing generated dependency can break includes from transform TableGen output.
- Link dependencies need to track ops actually created by patterns; underlinking may only show up in downstream builds.
- Because this target hosts many unrelated Tensor patterns, incremental changes can have broad rebuild and link impact.

## Test/build signals

The primary signal is successful compilation and linkage of `MLIRTensorTransforms`. Behavioral signals come from Tensor transform, bufferization, vector-transfer folding, runtime verification, reshape, concat, and subset-op tests that depend on this target's pattern-population functions.
