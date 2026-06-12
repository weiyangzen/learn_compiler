# Research: sources/llvm-project/mlir/include/mlir/Dialect/Tosa/IR/CMakeLists.txt

## Purpose
This CMake file configures generated TOSA dialect IR artifacts: ops, docs, interfaces, types, attributes, bytecode, enums, and availability metadata.

## Important APIs and Data Structures
It declares the `TosaOps` dialect target and dialect docs, adds the `TosaInterfaces` generated interface target, generates type and attribute definitions from `TosaOps.td`, generates bytecode support from `TosaDialectBytecode.td`, generates enums from `TosaOpBase.td`, and generates availability interface declarations/definitions plus implementation fragments from `TosaOps.td`.

## Control Flow
CMake switches `LLVM_TARGET_DEFINITIONS` between the relevant `.td` files and invokes `mlir_tablegen` with specialized generators. Generated targets such as `MLIRTosaAttributesIncGen`, `MLIRTosaDialectBytecodeIncGen`, `MLIRTosaEnumsIncGen`, and `MLIRTosaAvailabilityIncGen` become dependencies for TOSA C++ compilation.

## Dependencies
The file depends on MLIR CMake macros and TableGen backends for dialects, docs, interfaces, typedefs, attrdefs, bytecode, enums, and availability interfaces. It directly depends on `TosaOps.td`, `TosaDialectBytecode.td`, and `TosaOpBase.td`.

## Integration Points
Generated files are included by `TosaOps.h` and TOSA implementation sources. Availability generation ties operation definitions to target profile/extension/version checks, while bytecode generation integrates TOSA with MLIR bytecode serialization.

## Risks
Using the wrong target definition file for a generator can produce missing or inconsistent generated includes. Build-order issues can appear in parallel builds if incgen targets are not attached to libraries that include the generated files.

## Test and Build Signals
Build signals include successful generation of all TOSA inc targets and compilation of TOSA IR libraries. Test signals include dialect doc generation, bytecode round trips, and availability interface tests for TOSA operations.
