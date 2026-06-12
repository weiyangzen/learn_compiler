# Research: sources/llvm-project/mlir/include/mlir/Dialect/WasmSSA/IR/CMakeLists.txt

## Purpose
This CMake file declares TableGen generation rules for the WasmSSA dialect's type constraints, op interfaces, ops, and generated dialect documentation.

## Important APIs/Data Structures
It sets `LLVM_TARGET_DEFINITIONS` to `WasmSSATypes.td`, `WasmSSAInterfaces.td`, and `WasmSSAOps.td` in sequence. It invokes `mlir_tablegen` for type constraint declarations/definitions and op interface declarations/definitions. It creates `MLIRWasmSSAInterfacesIncGen` with `add_mlir_dialect_tablegen_target`, then uses `add_mlir_dialect(WasmSSAOps wasmssa)` and `add_mlir_doc`.

## Control Flow
CMake first generates type constraints, then interface includes, then op/dialect includes and documentation. The order matters because `WasmSSA.h` includes generated type constraints, interfaces, type definitions, and op classes.

## Dependencies
The file depends on `WasmSSATypes.td`, `WasmSSAInterfaces.td`, and `WasmSSAOps.td`, plus MLIR CMake macros for TableGen and documentation generation.

## Integration Points
Generated files are consumed by `WasmSSA.h` and by implementation files outside this listed subset. The documentation rule contributes dialect docs under `Dialects/` for the `wasmssa` dialect.

## Risks
The target definitions are stateful; using the wrong `.td` file before a `mlir_tablegen` command would generate incorrect includes. Generated interface target dependencies must remain available to any target compiling interface users.

## Test/Build Signals
CMake configure should create the WasmSSA TableGen targets. Build should produce `WasmSSATypeConstraints.*.inc`, `WasmSSAInterfaces.*.inc`, generated op/dialect/type includes from `add_mlir_dialect`, and dialect documentation.
