# Research: sources/llvm-project/mlir/lib/Conversion/SCFToGPU/CMakeLists.txt

## Purpose
Defines the `MLIRSCFToGPU` conversion library target for lowering affine loop nests and mapped `scf.parallel` loops to GPU launch operations.

## Important APIs/data structures
The target builds `SCFToGPU.cpp` and `SCFToGPUPass.cpp`, depends on generated pass headers, and links public dependencies for affine, arith, complex, GPU transforms, IR, linalg, memref, pass, support, side-effect interfaces, and transforms.

## Control Flow
CMake compiles both the pattern/helper implementation and pass wrappers into a single conversion library.

## Dependencies
Key public dependencies are `MLIRAffineDialect`, `MLIRAffineToStandard`, `MLIRArithDialect`, `MLIRGPUTransforms`, `MLIRMemRefDialect`, `MLIRSideEffectInterfaces`, and `MLIRTransforms`, among others listed in the target.

## Integration Points
Provides `convertAffineLoopNestToGPULaunch`, `populateParallelLoopToGPUPatterns`, GPU legality configuration/finalization, and generated conversion passes.

## Risks
This target pulls in several dialects because the conversion clones arbitrary loop bodies and analyzes memory effects. Removing a seemingly indirect dependency can break nested-body conversion or legality checks.

## Test/build signals
Build should be paired with tests for affine-to-launch and mapped parallel-to-launch passes, including nested mappings, reductions, memref side effects, and cleanup of temporary visited attributes.
