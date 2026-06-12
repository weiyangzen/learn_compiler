# Research: sources/llvm-project/mlir/include/mlir/Dialect/AMDGPU/IR/CMakeLists.txt

## Purpose
Configures TableGen generation for the AMDGPU MLIR dialect, dialect docs, enums, and attributes.

## Important APIs/data structures
Uses `add_mlir_dialect(AMDGPU amdgpu)` to generate core dialect/op declarations from AMDGPU TableGen inputs. Defines `MLIRAMDGPUEnumsGen` and `MLIRAMDGPUAttributesIncGen` targets for generated enum and attribute include files.

## Control flow
CMake switches `LLVM_TARGET_DEFINITIONS` from `AMDGPUEnums.td` to `AMDGPUAttrs.td`, runs `mlir_tablegen` for declarations and definitions, then registers generated targets.

## Dependencies
Depends on MLIR CMake macros such as `add_mlir_dialect`, `add_mlir_doc`, `mlir_tablegen`, and `add_mlir_dialect_tablegen_target`.

## Integration points
Generated headers are consumed by AMDGPU dialect C++ implementation and dependent libraries. Documentation generation contributes AMDGPU dialect docs under `Dialects/`.

## Risks
Changing target names or generated file names can break downstream CMake dependencies. Missing `LLVM_TARGET_DEFINITIONS` resets would generate files from the wrong `.td`.

## Test/build signals
The primary signal is a successful MLIR CMake configure/build with AMDGPU dialect generation enabled. Generated doc and include targets should rebuild when enum or attr `.td` files change.
