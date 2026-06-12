# Research: sources/llvm-project/mlir/examples/standalone/standalone-plugin/CMakeLists.txt

## Purpose
Builds the standalone dialect/pass plugin module for `mlir-opt`.

## Important APIs/Data Structures
Target `StandalonePlugin` via `add_llvm_library(... MODULE BUILDTREE_ONLY ... PLUGIN_TOOL mlir-opt)`, dependency and link library `MLIRStandalone`.

## Control Flow
The file declares a build-tree-only plugin shared module, links it against the standalone library, and adds the generated include directory.

## Dependencies
Depends on LLVM plugin support, `mlir-opt`, and `MLIRStandalone`.

## Integration Points
Integrated into standalone tests on non-Windows platforms and demonstrates MLIR plugin registration.

## Risks
Plugin build/install behavior is platform-sensitive and intentionally limited to build-tree testing.

## Test/Build Signals
Signals are a built plugin module and successful loading by `mlir-opt` plugin mechanisms.
