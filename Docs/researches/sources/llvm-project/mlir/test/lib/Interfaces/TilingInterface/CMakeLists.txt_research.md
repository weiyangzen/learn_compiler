# Research: sources/llvm-project/mlir/test/lib/Interfaces/TilingInterface/CMakeLists.txt

## Purpose
This CMake file defines generated transform dialect test operations and the `MLIRTilingInterfaceTestPasses` library for testing `TilingInterface` transformations.

## Important APIs/Data Structures
- `LLVM_TARGET_DEFINITIONS` points TableGen at `TestTilingInterfaceTransformOps.td`.
- `mlir_tablegen` emits op declarations and definitions.
- `add_public_tablegen_target(MLIRTestTilingInterfaceTransformOpsIncGen)` exposes generated headers.
- `add_mlir_library(MLIRTilingInterfaceTestPasses ...)` builds the C++ implementation.

## Control Flow
CMake runs TableGen to produce `.h.inc` and `.cpp.inc`, declares the public generation target, then builds the C++ transform-op implementation with a dependency on generated files.

## Dependencies
The target links Affine, Arith, Index, Linalg, Linalg transforms, MemRef, SCF, SCF transforms, Tensor, Tensor tiling interface implementation, and Transform dialect libraries.

## Integration Points
The generated ops and extension are registered into the Transform dialect for lit tests that exercise tiling and fusion through transform IR.

## Risks
Generated include ordering is critical; the library must depend on `MLIRTestTilingInterfaceTransformOpsIncGen`. Link dependencies must track transform implementation changes.

## Test/Build Signals
Signals include successful TableGen output generation, successful compilation of `TestTilingInterfaceTransformOps.cpp`, and lit tests parsing `transform.test.*` ops.
