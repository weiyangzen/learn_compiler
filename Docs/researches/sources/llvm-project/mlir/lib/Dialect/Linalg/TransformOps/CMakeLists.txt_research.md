# Research: sources/llvm-project/mlir/lib/Dialect/Linalg/TransformOps/CMakeLists.txt

## Purpose

This CMake file defines the `MLIRLinalgTransformOps` dialect library. It collects the implementation files for Linalg transform dialect extensions, GPU heuristics, match ops, transform ops, and custom syntax helpers.

## Important APIs/data structures

- `add_mlir_dialect_library(MLIRLinalgTransformOps ...)` declares the library target.
- `ADDITIONAL_HEADER_DIRS` points consumers and build rules at the public transform-op headers.
- `DEPENDS` lists generated TableGen artifacts for Linalg match ops, transform ops, and transform enums.
- `LINK_LIBS PUBLIC` exposes required MLIR libraries to downstream users.

## Control Flow

At configure/generate time, this target gathers five implementation files: `DialectExtension.cpp`, `GPUHeuristics.cpp`, `LinalgMatchOps.cpp`, `LinalgTransformOps.cpp`, and `Syntax.cpp`. It depends on generated `.inc` files, then links with dialects and transform utilities needed by those implementations.

## Dependencies

The library links against Affine, Arith, Bufferization, Func, Index, Linalg, Parser, SCF, Transform, Vector, IR, and interface libraries. These link dependencies reflect the transform ops' ability to parse transform syntax, inspect Linalg IR, create SCF/GPU/vector/tensor operations, and run rewrite utilities.

## Integration Points

Downstream MLIR tools and libraries use `MLIRLinalgTransformOps` when they need Linalg-specific transform dialect operations. The target also provides the implementation backing the dialect extension registration function from `DialectExtension.cpp`.

## Risks

Missing generated dependencies would cause parallel builds to race or fail. Missing link libraries would usually appear as unresolved symbols for transform op implementations, rewrite pattern helpers, or dialect classes. Adding new transform ops often requires updating both the source list and the generated dependency list.

## Test/build signals

The primary signal is successful CMake generation and compilation of the `MLIRLinalgTransformOps` target. Link failures in tools that use Linalg transform ops are strong indicators that this file is missing a dependency.
