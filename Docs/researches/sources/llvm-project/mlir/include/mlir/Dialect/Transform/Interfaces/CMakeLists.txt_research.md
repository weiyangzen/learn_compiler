# Research: sources/llvm-project/mlir/include/mlir/Dialect/Transform/Interfaces/CMakeLists.txt

## Purpose
Configures TableGen generation for Transform dialect op, type, attr, and match interfaces.

## Important APIs/data structures
Uses `add_mlir_interface(TransformInterfaces)` for op interfaces, explicit `mlir_tablegen` invocations for `TransformTypeInterfaces.*.inc` and `TransformAttrInterfaces.*.inc`, and `add_mlir_interface(MatchInterfaces)` for matching interfaces.

## Control flow
CMake first emits Transform op interface headers/defs and docs. It then switches `LLVM_TARGET_DEFINITIONS` to `TransformInterfaces.td` to generate type and attr interfaces manually. Finally, it generates `MatchInterfaces` and adds dependencies so match interfaces see transform interfaces.

## Dependencies
Depends on `TransformInterfaces.td` and `MatchInterfaces.td`, MLIR TableGen macros, and the `mlir-headers` aggregate target.

## Integration points
The generated `.inc` files are included by `TransformInterfaces.h`, `MatchInterfaces.h`, and downstream generated/handwritten code.

## Risks
The comment notes that `add_mlir_interface(TransformInterfaces)` only generates op interfaces despite the name. Dependency ordering is important because match interfaces inherit from transform interfaces.

## Test/build signals
Primary signal is CMake/TableGen success for `MLIRTransformInterfacesIncGen`, `MLIRTransformDialectTypeInterfacesIncGen`, `MLIRTransformDialectAttrInterfacesIncGen`, and `MLIRMatchInterfacesIncGen`.
