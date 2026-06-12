# Research: sources/llvm-project/mlir/include/mlir/Dialect/ArmSME/IR/ArmSME.h

## Purpose
This header is the public C++ include for the ArmSME dialect. It gathers core MLIR headers, generated dialect declarations, generated enums/attributes, generated operation declarations, and generated intrinsic operation declarations.

## Important APIs/Data Structures
The header includes `ArmSMEDialect.h.inc`, `ArmSMEEnums.h.inc`, `ArmSMEAttrDefs.h.inc`, `ArmSMEOps.h.inc`, and `ArmSMEIntrinsicOps.h.inc`. It also includes `ArmSMEOpInterfaces.h` so tile operation interfaces are available with the op classes.

## Control Flow
Consumers include this file to get the ArmSME dialect class, high-level ArmSME ops, intrinsic wrapper ops, enum attributes, and op interfaces. Generated declarations are controlled by `GET_ATTRDEF_CLASSES` and `GET_OP_CLASSES`.

## Dependencies
It depends on MLIR `BytecodeOpInterface`, `Dialect`, op definition/implementation headers, builtin/vector types, function interfaces, side-effect interfaces, and the ArmSME op interface header.

## Integration Points
Passes, conversions, tile allocation, vector legalization, and lowering code use this header to create or inspect ArmSME IR. It is the central bridge between TableGen definitions in `ArmSME.td`, `ArmSMEOps.td`, and `ArmSMEIntrinsicOps.td` and C++ implementation.

## Risks
Generated include order matters: attributes/enums and interfaces must be visible before op classes that reference them. Drift between CMake-generated filenames and include names will break all ArmSME users.

## Test/Build Signals
The header is validated by compiling ArmSME dialect libraries and tests. Parser/printer and lowering tests confirm generated op and intrinsic classes are registered and usable.
