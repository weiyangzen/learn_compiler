# Research: sources/llvm-project/mlir/test/lib/Dialect/CMakeLists.txt

## Purpose
Aggregates subdirectories for MLIR dialect test pass libraries under `mlir/test/lib/Dialect`.

## Important APIs/Data Structures
- Subdirectories added from this file: `Affine`, `Arith`, `ArmSME`, `Bufferization`, `ControlFlow`, `DLTI`, `Func`, `GPU`, `Linalg`, `LLVM`, `Math`, `MemRef`, `Shard`, `NVGPU`, `OpenACC`, `SCF`, `Shape`, `SPIRV`, `Tensor`, `Test`, `TestDyn`, `TestIRDLToCpp`, `Tosa`, `Transform`, `Vector`, `XeGPU`.

## Control Flow
CMake evaluates this file during the MLIR test library build, adds any listed subdirectories, declares the MLIR test library target when present, compiles the listed sources, and exposes public link dependencies to consumers.

## Dependencies
- Depends on the listed child directories participating in the dialect test build.

## Integration Points
- Integrates this directory into the larger MLIR test pass build graph.

## Risks
- Missing a source file or link library here will surface as a build or link failure rather than a runtime pass failure.
- As an aggregator, omitting a subdirectory prevents all of that dialect folder's test passes from being built.

## Test/Build Signals
Build signal is CMake successfully configuring and building the declared target/subdirectories; runtime signal is downstream availability of the compiled test pass registrations.
