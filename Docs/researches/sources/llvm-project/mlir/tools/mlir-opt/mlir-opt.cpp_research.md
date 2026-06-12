# Research: sources/llvm-project/mlir/tools/mlir-opt/mlir-opt.cpp

## Purpose
This is the standalone `mlir-opt` driver. It registers MLIR passes, dialects, extensions, optional test passes/dialects, GPU-to-LLVM IR translations, and then invokes `MlirOptMain`.

## Important APIs/data structures
- `registerAllPasses`, `registerAllDialects`, and `registerAllExtensions` populate production infrastructure.
- `registerTestPasses` is a test-only function that calls many test pass registration hooks.
- `DialectRegistry` carries dialects and translation interfaces into `MlirOptMain`.
- `registerAllGPUToLLVMIRTranslations` is explicitly called as a temporary translation registration mechanism.

## Control flow
At startup, `main` registers production passes, optionally registers test passes, builds and fills a dialect registry, registers GPU-to-LLVM translations, optionally registers test dialects/extensions, and calls `MlirOptMain` with a description string. Test registration is a long sequence of direct calls guarded by `MLIR_INCLUDE_TESTS` and some PDL-specific preprocessor checks.

## Dependencies
The file depends on MLIR config, IR, pass manager, pass initialization, dialect/extension initialization, LLVM IR translation registration, and the `MlirOptMain` library. Test builds depend on many test-library registration functions declared locally because they have no public header.

## Integration points
`mlir-opt` is the main integration surface for MLIR pass pipelines and lit tests. This file bridges compiled-in production/test registrations with the reusable optimizer driver and plugin-capable build target.

## Risks
The local forward declarations and CMake `test_libs` list must remain consistent. Duplicate-looking declarations/calls exist and should be treated carefully because changing them can affect registration availability. The GPU translation TODO indicates a known temporary dependency on direct translation registration.

## Test/build signals
Successful execution can parse and run registered pass pipelines through `MlirOptMain`. Build/link success in `MLIR_INCLUDE_TESTS` mode is a strong signal that all declared test registrations are backed by linked libraries.
