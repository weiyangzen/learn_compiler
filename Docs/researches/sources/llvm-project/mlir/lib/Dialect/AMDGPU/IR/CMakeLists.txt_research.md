# Research: sources/llvm-project/mlir/lib/Dialect/AMDGPU/IR/CMakeLists.txt

## Purpose
Builds the AMDGPU IR dialect library.

## Important APIs/data structures
Defines `MLIRAMDGPUDialect` from attribute, dialect, enum, operation, and type implementation files.

## Control Flow
CMake declares one `add_mlir_dialect_library` target with generated dependencies and public link libraries.

## Dependencies
Depends on `MLIRAMDGPUEnumsGen`, `MLIRAMDGPUAttributesIncGen`, `MLIRAMDGPUIncGen`, and links Arith, ROCDL, GPU, Vector, IR, side-effect interfaces, and MemRef utilities.

## Integration Points
This target is consumed by AMDGPU transforms, utilities, and conversions that need AMDGPU IR definitions.

## Risks
Generated dependency omissions can create parallel-build races. Public dependency choices affect downstream dialect users.

## Test/build signals
Successful build of `MLIRAMDGPUDialect` and downstream AMDGPU transform targets is the key signal.
