# Research: sources/llvm-project/mlir/lib/Dialect/Affine/Utils/CMakeLists.txt

## Purpose

This CMake file defines the `MLIRAffineUtils` dialect library. The library packages Affine dialect utility implementations used by affine transformations, analyses, and related MLIR passes.

## Important APIs/data structures

The build target is declared with `add_mlir_dialect_library(MLIRAffineUtils ...)`.

The source files included in the target are:

- `LoopFusionUtils.cpp`
- `LoopUtils.cpp`
- `Utils.cpp`
- `ViewLikeInterfaceUtils.cpp`

The target declares an additional header directory rooted at `${MLIR_MAIN_INCLUDE_DIR}/mlir/Dialect/Affine`, matching the public Affine dialect include layout.

## Control Flow

CMake configures a single MLIR dialect library target. The source list is compiled into `MLIRAffineUtils`, then CMake links it against the listed public MLIR libraries. Because the link dependencies are marked `PUBLIC`, downstream targets linking `MLIRAffineUtils` inherit the required include and link relationships.

There is no runtime control flow in this file. Its effect is entirely at configure, build-system generation, compile, and link time.

## Dependencies

The public link dependencies are:

- `MLIRAffineDialect`
- `MLIRAffineAnalysis`
- `MLIRAnalysis`
- `MLIRArithUtils`
- `MLIRFuncDialect`
- `MLIRMemRefDialect`
- `MLIRTransformUtils`
- `MLIRViewLikeInterface`

These dependencies reflect the implementation files: loop fusion and loop utilities need affine analysis, generic analysis helpers, arith utilities, function and memref dialect types, transform helpers, and view-like interface support.

## Integration Points

`MLIRAffineUtils` is the build artifact that exposes Affine utility implementations to other MLIR libraries and tools. Pass libraries that use affine loop tiling, unrolling, fusion, data-copy generation, or view-like helpers depend on this target rather than compiling these `.cpp` files directly.

The `ADDITIONAL_HEADER_DIRS` entry keeps generated build metadata aligned with the public Affine include tree, so IDE integration, install rules, and MLIR's CMake helper macros can associate the library with Affine headers.

## Risks

Adding a utility source here without listing its required dependency can produce link failures only in configurations that do not already pull that dependency transitively. Conversely, unnecessary public dependencies increase rebuild surface and downstream link coupling.

Removing or renaming a source file from this list breaks any API implemented only in that file, even if headers still compile.

Because all listed link dependencies are public, private implementation-only dependencies should not be added casually. They become part of the target's propagation surface.

## Test/build signals

The primary signal is successful CMake configuration and compilation of the `MLIRAffineUtils` target.

Useful build checks include:

- Building `MLIRAffineUtils` directly.
- Building affine transformation pass libraries and tools that use affine utilities.
- Running MLIR affine tests that exercise loop fusion, loop utilities, data copy generation, and view-like affine helpers.

No source-level unit behavior lives in this file, so failures usually appear as missing symbols, missing generated include paths, or unresolved target dependencies.
