# Research: sources/llvm-project/mlir/include/mlir/Dialect/UB/IR/CMakeLists.txt

## Purpose
Configures TableGen generation for the UB dialect operations, dialect class, attributes, attr interfaces, and documentation.

## Important APIs/data structures
Generates `UBOps.h.inc`, `UBOps.cpp.inc`, dialect decl/def includes, attribute decl/def includes for dialect `ub`, and attr interface decl/def includes from `UBOpsInterfaces.td`. Creates `MLIRUBOpsIncGen` and `MLIRUBOpsInterfacesIncGen`.

## Control flow
CMake first processes `UBOps.td` for ops/dialect/attrs/docs, then switches to `UBOpsInterfaces.td` to generate attr interfaces.

## Dependencies
Depends on `UBOps.td`, `UBOpsInterfaces.td`, and MLIR TableGen CMake helpers.

## Integration points
Generated includes are consumed by `UBOps.h` and UB dialect implementation sources.

## Risks
The attrdef dialect flag must remain `ub` or generated attribute classes will not align with the dialect. Interface generation must happen before headers including `UBOpsInterfaces.h.inc`.

## Test/build signals
Build targets `MLIRUBOpsIncGen` and `MLIRUBOpsInterfacesIncGen`, plus generated dialect docs, are primary signals.
