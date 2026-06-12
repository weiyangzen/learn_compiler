# Research: sources/llvm-project/mlir/examples/standalone/lib/Standalone/CMakeLists.txt

## Purpose
Builds the C++ standalone dialect library.

## Important APIs/Data Structures
Target `MLIRStandalone` via `add_mlir_dialect_library`, sources `StandaloneDialect.cpp`, `StandaloneOps.cpp`, `StandalonePasses.cpp`, and `StandaloneTypes.cpp`, dependencies `MLIRStandaloneOpsIncGen` and `MLIRStandalonePassesIncGen`, and linked MLIR libraries.

## Control Flow
The file declares the dialect library, wires generated include dependencies, and links core MLIR dialect, IR, parser, pass, side-effect, transform, and support libraries.

## Dependencies
Depends on generated tablegen targets and MLIR libraries such as `MLIRIR`, `MLIRFuncDialect`, `MLIRPass`, `MLIRTransforms`, and `MLIRInferTypeOpInterface`.

## Integration Points
This is the implementation library used by tools, plugin, C API, and Python extension aggregation.

## Risks
Missing generated dependencies or link libraries will surface as include or symbol failures. The target is part of global MLIR dialect library properties through `add_mlir_dialect_library`.

## Test/Build Signals
Signals are successful `MLIRStandalone` build and link by all consumers.
