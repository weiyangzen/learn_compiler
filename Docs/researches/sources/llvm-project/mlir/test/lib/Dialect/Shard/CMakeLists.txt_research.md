# Research: sources/llvm-project/mlir/test/lib/Dialect/Shard/CMakeLists.txt

## Purpose
Builds Shard dialect test passes for op lowering and resharding partition tests.

## Important APIs/Data Structures
- `add_mlir_library` target: `MLIRShardTest`.
- Source files compiled by this target: `TestOpLowering.cpp`, `TestReshardingPartition.cpp`.

## Control Flow
CMake evaluates this file during the MLIR test library build, adds any listed subdirectories, declares the MLIR test library target when present, compiles the listed sources, and exposes public link dependencies to consumers.

## Dependencies
- Depends on the listed local `.cpp` test-pass sources being present in the same directory.

## Integration Points
- Integrates this directory into the larger MLIR test pass build graph.
- Produces `MLIRShardTest`, which is expected to be linked into MLIR test tooling.

## Risks
- Missing a source file or link library here will surface as a build or link failure rather than a runtime pass failure.

## Test/Build Signals
Build signal is CMake successfully configuring and building the declared target/subdirectories; runtime signal is downstream availability of the compiled test pass registrations.
