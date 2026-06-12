# Research: sources/llvm-project/mlir/include/mlir/Dialect/ArmSME/CMakeLists.txt

## Purpose
This top-level CMake file wires the ArmSME dialect include tree into the MLIR build by adding the IR and Transforms subdirectories.

## Important APIs/Data Structures
It calls `add_subdirectory(IR)` and `add_subdirectory(Transforms)`.

## Control Flow
CMake descends into the IR rules first and then transform rules, making generated dialect/op/interface/pass artifacts available to dependent build targets.

## Dependencies
It depends on the nested `IR/CMakeLists.txt` and `Transforms/CMakeLists.txt` files. Those files define TableGen targets for ArmSME ops, intrinsics, interfaces, conversions, passes, enums, and docs.

## Integration Points
This file is the build entry point for all ArmSME include-level generation. Parent MLIR CMake files include this directory to enable ArmSME dialect and transform declarations.

## Risks
Omitting either subdirectory would remove generated include targets and break downstream builds. The order is simple but IR generation must be available for transform code that references ArmSME dialect types and enums.

## Test/Build Signals
Successful configuration should discover both subdirectories. Build failures would appear as missing generated ArmSME op or pass includes.
