# Research: sources/llvm-project/mlir/test/lib/Dialect/Linalg/CMakeLists.txt

## Purpose
Builds Linalg dialect test passes covering decomposition, unit-dimension dropping, elementwise fusion, greedy fusion, rank reduction, general transforms, and pad fusion.

## Important APIs/Data Structures
- `add_mlir_library` target: `MLIRLinalgTestPasses`.
- Source files compiled by this target: `TestLinalgDecomposeOps.cpp`, `TestLinalgDropUnitDims.cpp`, `TestLinalgElementwiseFusion.cpp`, `TestLinalgFusionTransforms.cpp`, `TestLinalgRankReduceContractionOps.cpp`, `TestLinalgTransforms.cpp`, `TestPadFusion.cpp`.

## Control Flow
CMake evaluates this file during the MLIR test library build, adds any listed subdirectories, declares the MLIR test library target when present, compiles the listed sources, and exposes public link dependencies to consumers.

## Dependencies
- Depends on the listed local `.cpp` test-pass sources being present in the same directory.

## Integration Points
- Integrates this directory into the larger MLIR test pass build graph.
- Produces `MLIRLinalgTestPasses`, which is expected to be linked into MLIR test tooling.

## Risks
- Missing a source file or link library here will surface as a build or link failure rather than a runtime pass failure.

## Test/Build Signals
Build signal is CMake successfully configuring and building the declared target/subdirectories; runtime signal is downstream availability of the compiled test pass registrations.
