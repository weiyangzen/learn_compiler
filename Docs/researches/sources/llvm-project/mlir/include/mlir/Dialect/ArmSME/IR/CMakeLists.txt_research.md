# Research: sources/llvm-project/mlir/include/mlir/Dialect/ArmSME/IR/CMakeLists.txt

## Purpose
This CMake file generates all ArmSME IR-layer artifacts: dialect/op declarations, enum/attribute definitions, LLVM conversion tables, op interface declarations, intrinsic op declarations, and documentation.

## Important APIs/Data Structures
It calls `add_mlir_dialect(ArmSME arm_sme ArmSME)`, generates `ArmSMEOps.*.inc`, `ArmSMEEnums.*.inc`, `ArmSMEAttrDefs.*.inc`, `ArmSMEOpsConversions.inc`, `ArmSMEOpInterfaces.*.inc`, `ArmSMEIntrinsicOps.*.inc`, `ArmSMEIntrinsicConversions.inc`, and documentation for high-level and intrinsic ops.

## Control Flow
CMake switches `LLVM_TARGET_DEFINITIONS` between `ArmSMEOps.td` and `ArmSMEIntrinsicOps.td` to generate the appropriate artifacts. Separate TableGen targets make op, conversion, interface, and intrinsic outputs available to implementation libraries.

## Dependencies
It depends on MLIR dialect, TableGen, interface, conversion, and documentation CMake macros. Source dependencies are `ArmSMEOps.td` and `ArmSMEIntrinsicOps.td`, both of which include `ArmSME.td`.

## Integration Points
The generated files are consumed by `ArmSME.h`, interface implementations, LLVM conversion code, and generated documentation. This CMake file is the build bridge from declarative ArmSME IR to C++ dialect libraries.

## Risks
Incorrect target definitions or generated filenames break includes across the ArmSME dialect. Conversion generation must be run for both high-level ops and intrinsic ops where LLVM lowering expects conversion tables.

## Test/Build Signals
Signals include successful generation of all ArmSME `.inc` files and docs. End-to-end build failures will usually show missing generated headers, missing enum definitions, or missing conversion include files.
