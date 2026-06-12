# Research: sources/llvm-project/mlir/tools/mlir-runner/CMakeLists.txt

## Purpose
This CMake file builds `mlir-runner`, the CPU/JIT execution driver for MLIR lowered to LLVM IR.

## Important APIs/data structures
- `LLVM_LINK_COMPONENTS` includes core/support/native target codegen components.
- `add_mlir_tool(... EXPORT_SYMBOLS)` creates a symbol-exporting executable.
- `mlir_target_link_libraries` links MLIR analysis, LLVM dialect, parser, support, translation, and LLVM IR export libraries.
- `target_link_libraries` links `MLIRExecutionEngine` and `MLIRJitRunner`.
- A sanitizer guard controls Linux `--exclude-libs,ALL` link option.

## Control flow
CMake declares the target, updates compile flags, links MLIR and execution engine libraries, and adds a Linux link option to avoid re-exporting static-library symbols when sanitizers are not enabled.

## Dependencies
It depends on native LLVM target support, MLIR LLVM dialect and translation libraries, execution engine, and JIT runner.

## Integration points
The file wires the runner executable to both MLIR-to-LLVM translation and runtime JIT execution support. The parent tools CMake only includes this directory when execution engine support is enabled.

## Risks
The exclude-libs option is intentionally disabled for sanitizer builds because ASan/UBSan can otherwise hit link errors. Symbol export is needed for runtime execution scenarios.

## Test/build signals
Successful build produces `mlir-runner`. Link behavior should differ correctly based on `LLVM_USE_SANITIZER`.
