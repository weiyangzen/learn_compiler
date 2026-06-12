# Research: sources/llvm-project/mlir/lib/Dialect/MemRef/Transforms/CMakeLists.txt

## Purpose

This CMake file defines the `MLIRMemRefTransforms` library. It collects MemRef transformation passes, pattern populations, interface external models, and utility-driven rewrites into a single public MLIR library target.

## Important APIs/data structures

- `add_mlir_dialect_library(MLIRMemRefTransforms ...)` creates the transform library target.
- The source list includes interface implementations and transformation files such as `ComposeSubView.cpp`, `ElideReinterpretCast.cpp`, `EmulateWideInt.cpp`, `EmulateNarrowType.cpp`, `FoldMemRefAliasOps.cpp`, `MultiBuffer.cpp`, and related expansion/normalization passes.
- `DEPENDS MLIRMemRefPassIncGen` ensures generated pass declarations are available.
- `LINK_LIBS PUBLIC` declares dialect, transform, pass, utility, and interface dependencies.

## Control Flow

This file is build configuration rather than runtime code. It declares the source compilation unit set, public header root, generated pass dependency, and public link libraries needed by consumers of MemRef transforms.

## Dependencies

The target links Affine transforms/utilities, Arith dialect/transforms, dialect utilities, Func, GPU, InferTypeOpInterface, LoopLikeInterface, MemRef dialect/utilities, NVGPU, Pass, Tensor, generic Transforms, ValueBoundsOpInterface, and Vector dialect. Those libraries support the transformation implementations in this directory.

## Integration Points

`MLIRMemRefTransforms` is the library target used by pass pipelines, tools, and transform dialect implementations that need MemRef rewrite and conversion functionality. `MLIRMemRefTransformOps` links against this target.

## Risks

The source list and link list must stay synchronized with pass implementation files. Adding a transform without updating `MLIRMemRefPassIncGen` or the link libraries can cause build races or downstream link failures. Public link dependencies are important because transform population functions are called from other libraries.

## Test/build signals

Primary signals are CMake configuration success, generated pass include availability, and successful linkage of tools using MemRef transforms. Build failures mentioning missing pass definitions, dialect symbols, value-bounds symbols, vector symbols, or MemRef utility functions point to this target.
