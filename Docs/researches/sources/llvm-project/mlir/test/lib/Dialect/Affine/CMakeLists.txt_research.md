# Research: sources/llvm-project/mlir/test/lib/Dialect/Affine/CMakeLists.txt

## Purpose
Builds the Affine dialect test pass library, aggregating analysis, loop transform, data copy, reification, fusion, mapping, permutation, and vectorization utility tests.

## Important APIs/Data Structures
- `add_mlir_library` target: `MLIRAffineTransformsTestPasses`.
- Source files compiled by this target: `TestAffineDataCopy.cpp`, `TestAffineLoopUnswitching.cpp`, `TestAffineLoopParametricTiling.cpp`, `TestAccessAnalysis.cpp`, `TestDecomposeAffineOps.cpp`, `TestReifyValueBounds.cpp`, `TestLoopFusion.cpp`, `TestLoopMapping.cpp`, `TestLoopPermutation.cpp`, `TestVectorizationUtils.cpp`.
- Public link libraries: `MLIRTestDialect`.

## Control Flow
CMake evaluates this file during the MLIR test library build, adds any listed subdirectories, declares the MLIR test library target when present, compiles the listed sources, and exposes public link dependencies to consumers.

## Dependencies
- Depends on the public MLIR/LLVM libraries listed in `LINK_LIBS PUBLIC`.
- Depends on the listed local `.cpp` test-pass sources being present in the same directory.

## Integration Points
- Integrates this directory into the larger MLIR test pass build graph.
- Produces `MLIRAffineTransformsTestPasses`, which is expected to be linked into MLIR test tooling.

## Risks
- Missing a source file or link library here will surface as a build or link failure rather than a runtime pass failure.

## Test/Build Signals
Build signal is CMake successfully configuring and building the declared target/subdirectories; runtime signal is downstream availability of the compiled test pass registrations.
