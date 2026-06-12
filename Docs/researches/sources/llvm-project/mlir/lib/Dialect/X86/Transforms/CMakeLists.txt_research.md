# Research: sources/llvm-project/mlir/lib/Dialect/X86/Transforms/CMakeLists.txt

## Purpose
This CMake file defines the `MLIRX86Transforms` library, collecting X86-specific vector and LLVM-export rewrite implementations.

## Important APIs/data structures
- The target is `add_mlir_dialect_library(MLIRX86Transforms ...)`.
- Sources include AVX transpose lowering, LLVM export legalization, vector-contract-to-FMA/dot-product/AMX rewrites, producer sinking, and FMA shuffling.
- Public link libraries include Arith, IR, Linalg, LLVM common conversion/dialect, VectorDialect, VectorUtils, X86Dialect, and X86Utils.

## Control Flow
CMake compiles all listed transform sources into a single library and publishes dependencies required by consumers such as X86 transform ops or conversion pipelines.

## Dependencies
The source list spans Vector, X86, Linalg, Arith, LLVM conversion, and X86 utility APIs. The CMake link list is the integration contract for those dependencies.

## Integration Points
`MLIRX86TransformOps` links this library to expose pattern population through transform dialect operations. MLIR tools and passes can link it directly to invoke X86 transform population functions.

## Risks
Adding or removing transform source files requires keeping this list synchronized. Missing public libraries can appear as downstream link failures, especially because transform ops use these pattern providers indirectly.

## Test/build signals
A successful build of `MLIRX86Transforms` validates the target. Functional tests should cover each source file's registered pattern population API and LLVM export conversion.
