# Research: sources/llvm-project/mlir/include/mlir/Dialect/ArmSME/Transforms/CMakeLists.txt

## Purpose
This CMake file generates ArmSME transform pass declarations, C API bindings, pass option enums, a TableGen target, and documentation.

## Important APIs/Data Structures
It sets `LLVM_TARGET_DEFINITIONS` to `Passes.td`, generates `Passes.h.inc`, `Passes.capi.h.inc`, `Passes.capi.cpp.inc`, `PassesEnums.h.inc`, and `PassesEnums.cpp.inc`, creates `MLIRArmSMETransformsIncGen`, and emits `ArmSMEPasses` documentation.

## Control Flow
TableGen runs before `Passes.h` and pass implementation files include generated declarations or enums. C API generation uses the `ArmSME` prefix for exported pass API symbols.

## Dependencies
It depends on MLIR pass TableGen and documentation CMake macros. The input is `Passes.td`, including pass enum definitions for streaming and ZA modes.

## Integration Points
Generated pass declarations are consumed by C++ pass registration, `mlir-opt`, and C API consumers. Generated enum headers are included by `Passes.h` for streaming/ZA pass options.

## Risks
Enum generation is required because pass factory declarations take generated enum types. Missing C API generation can break public integrations even if C++ pass registration works.

## Test/Build Signals
Successful generation of `MLIRArmSMETransformsIncGen` and docs is the build signal. Runtime tests should verify pass registration and command-line option parsing.
