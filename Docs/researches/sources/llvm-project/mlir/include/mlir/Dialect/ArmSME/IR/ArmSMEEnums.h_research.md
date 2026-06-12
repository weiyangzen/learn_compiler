# Research: sources/llvm-project/mlir/include/mlir/Dialect/ArmSME/IR/ArmSMEEnums.h

## Purpose
This header exposes generated C++ enum declarations for ArmSME dialect attributes and pass-related generated enum types used by C++ code.

## Important APIs/Data Structures
It includes `mlir/Dialect/ArmSME/IR/ArmSMEEnums.h.inc`, after including `mlir/IR/Dialect.h`. The generated enums originate from `ArmSMEOps.td` declarations such as tile type, tile slice layout, combining kind, and type size.

## Control Flow
Generated enum declarations are made available to C++ code that needs enum constants without including the full `ArmSME.h` op set. The include guard prevents repeated generation inclusion.

## Dependencies
It depends on MLIR dialect support and the TableGen output configured in `IR/CMakeLists.txt`.

## Integration Points
Utility headers such as `ArmSME/Utils/Utils.h` include this file to reference `TypeSize` and `ArmSMETileType`. Transform code and verifiers can use these enums for typed decisions.

## Risks
This wrapper must remain synchronized with the generated file name. Enum numeric and string values are defined in TableGen, so C++ users should not assume undocumented values beyond the generated API.

## Test/Build Signals
Compilation of utilities and transforms including this header is the main signal. Parser/printer tests for enum attributes validate generated enum spelling and conversions.
