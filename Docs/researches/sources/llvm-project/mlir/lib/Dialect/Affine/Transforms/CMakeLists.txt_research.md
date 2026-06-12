# Research: sources/llvm-project/mlir/lib/Dialect/Affine/Transforms/CMakeLists.txt

## Purpose
This CMake file defines the `MLIRAffineTransforms` library. It collects affine transformation pass implementations into one build target and publishes the dependencies needed by pass pipelines and downstream MLIR tools.

## Important APIs/data structures
The primary build API is `add_mlir_dialect_library(MLIRAffineTransforms ...)`. The source list includes data copy generation, index expansion, LICM, normalization, parallelization, scalar replacement, decomposition, alias folding, coalescing, fusion, tiling, unrolling, data-transfer pipelining, memref raising, value-bound reification, vectorization, and affine simplification passes.

## Control Flow
CMake configures a dialect library target from the listed `.cpp` files. It declares the affine include directory, depends on generated affine op/pass/interface headers, and links required dialect, analysis, utility, pass, and interface libraries publicly.

## Dependencies
Generated dependencies are `MLIRAffineOpsIncGen`, `MLIRAffinePassIncGen`, and `MLIRLoopLikeInterfaceIncGen`. Public link dependencies include affine dialect/analysis/utils, arith, IR, memref dialect/utils, pass infrastructure, SCF utils, side-effect interfaces, tensor, transform utils, value-bounds interface, vector dialect, and vector utils.

## Integration Points
This target is the build anchor for the affine transform pass factory functions and pattern population helpers implemented in the listed files. Pass registration or tools that use affine transformation pipelines should link this library.

## Risks
Omitting a source file would drop a pass implementation while generated declarations might still exist. Omitting a public dependency can break downstream links because many pass factories expose types from affine, func, vector, memref, or value-bounds interfaces. The target also includes `SuperVectorize.cpp`, which was not part of this work item but is part of the library build.

## Test/build signals
Successful build of `MLIRAffineTransforms` validates generated pass headers and link dependencies. Pass pipeline tests for any included affine transform indirectly verify that this target contains and exports the needed implementation.
