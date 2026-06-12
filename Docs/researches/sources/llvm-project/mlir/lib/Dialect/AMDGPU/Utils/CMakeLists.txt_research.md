# Research: sources/llvm-project/mlir/lib/Dialect/AMDGPU/Utils/CMakeLists.txt

## Purpose
Builds the AMDGPU utility library.

## Important APIs/data structures
Defines `MLIRAMDGPUUtils` from `Chipset.cpp`.

## Control Flow
CMake declares one `add_mlir_dialect_library` with AMDGPU utility headers and public link libraries.

## Dependencies
Links `MLIRAMDGPUDialect` and `MLIRSupport`.

## Integration Points
Consumed by AMDGPU transforms that need chipset parsing or utility support.

## Risks
Utility dependencies must stay lightweight; adding transform or conversion dependencies here could create build layering issues.

## Test/build signals
Successful build of `MLIRAMDGPUUtils` and transform targets that link it validates this file.
