# Research: sources/llvm-project/mlir/include/mlir/Dialect/SCF/IR/CMakeLists.txt

## Purpose
Configures TableGen generation for SCF dialect IR and device mapping attribute interfaces.

## Important APIs/Data Structures
Uses `add_mlir_dialect(SCFOps scf Ops)` for SCF operation/dialect classes and docs. It separately sets `LLVM_TARGET_DEFINITIONS` to `DeviceMappingInterface.td`, emits attribute interface declarations/definitions, and creates `MLIRDeviceMappingInterfacesIncGen`.

## Control Flow
CMake registers SCF op generation first, then generates device mapping interface headers from TableGen.

## Dependencies
Depends on `SCFOps.td` and `DeviceMappingInterface.td`, plus MLIR dialect/interface TableGen infrastructure.

## Integration Points
Provides generated headers included by `SCF.h` and `DeviceMappingInterface.h`.

## Risks
SCF op generation and device mapping interface generation are separate targets; consumers must depend on both when including both generated outputs.

## Test/Build Signals
Build signals are generated SCF op declarations/docs and generated device mapping interface headers. Compile failures in `SCF.h` or `DeviceMappingInterface.h` reveal target-order issues.
