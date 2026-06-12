# Research: sources/llvm-project/mlir/lib/Dialect/Quant/Utils/CMakeLists.txt

## Purpose
This file defines the `MLIRQuantUtils` library containing Quant utility support code.

## Important APIs/data structures
It uses `add_mlir_dialect_library` for `MLIRQuantUtils` with `UniformSupport.cpp` and `FakeQuantSupport.cpp`.

## Control Flow
CMake creates the utility target, records an additional public header directory, and links it against core MLIR IR, Quant dialect, and support libraries.

## Dependencies
Link dependencies are `MLIRIR`, `MLIRQuantDialect`, and `MLIRSupport`. The target also depends on Quant utility headers under the MLIR include directory.

## Integration Points
The library packages helper routines used by Quant-related imports, conversions, and constant/value quantization paths outside the core dialect library.

## Risks
The additional header path uses `QuantOps/Utils`; header location changes need matching CMake updates. Utilities link to the Quant dialect, so target ordering must ensure `MLIRQuantDialect` is available.

## Test/build signals
Successful build should compile fake-quant and uniform-quant utility code and link clients against `MLIRQuantUtils`. Missing include or unresolved Quant type symbols point to this target configuration.
