# Research: sources/llvm-project/mlir/test/CAPI/CMakeLists.txt

## Purpose
This CMake file defines MLIR C API test executables and links them against the appropriate C API libraries.

## Important APIs/Data Structures
The helper function `_add_capi_test_executable(name ... LINK_LIBS ...)` wraps `add_llvm_executable`, sets MLIR test folder metadata and `EXCLUDE_FROM_ALL`, applies LLVM compile flags, and links either `MLIR-C` dylib mode or explicit libraries. It defines executables such as `mlir-capi-ir-test`, `mlir-capi-irdl-test`, `mlir-capi-llvm-test`, `mlir-capi-pass-test`, and execution-engine tests gated by `MLIR_ENABLE_EXECUTION_ENGINE`.

## Control Flow
CMake first defines the helper, conditionally adds execution engine tests, then adds always-on C API tests with per-target source files and link libraries. The `MLIR_BUILD_MLIR_C_DYLIB` branch centralizes dynamic linking behavior.

## Dependencies
Dependencies include LLVM CMake helpers, MLIR C API libraries for IR, Func, LLVM, Passes, RegisterEverything, Transform, Translation, SMT, Quant, SparseTensor, PDL, and execution engine/conversion libraries when enabled.

## Integration Points
The targets named here are referenced by lit RUN lines in the C API test sources. The file connects source-level C API checks to build-system target creation.

## Risks
Tests are excluded from all, so lit or explicit target dependencies must build them before execution. Link-library lists must stay synchronized with headers and APIs used by each C test. Dylib mode can mask missing per-component link dependencies.

## Test/Build Signals
Successful CMake configuration and target build are primary signals. Runtime signals are lit invocations of the generated executables with FileCheck.
