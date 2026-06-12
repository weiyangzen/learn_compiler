# Research: sources/llvm-project/mlir/include/mlir/Dialect/LLVMIR/ROCDLDialect.h

## Purpose
Provides the public C++ include for the MLIR ROCDL dialect, which wraps AMDGPU/ROCm LLVM intrinsics and ROCDL-specific attributes.

## Important APIs/data structures
- Includes generated attribute classes via `ROCDLOpsAttributes.h.inc`.
- Includes generated operation classes via `ROCDLOps.h.inc`.
- Includes the generated dialect declaration via `ROCDLOpsDialect.h.inc`.
- Pulls in bytecode, LLVM dialect, base dialect, op definition, and side-effect interfaces needed by generated classes.

## Control flow
This header has no runtime control flow. Its structure is the standard MLIR dialect include sequence: include dependencies, define `GET_ATTRDEF_CLASSES`, include generated attributes, define `GET_OP_CLASSES`, include generated ops, then include generated dialect declarations.

## Dependencies
Depends on `mlir/Bytecode/BytecodeOpInterface.h`, `mlir/Dialect/LLVMIR/LLVMDialect.h`, `mlir/IR/Dialect.h`, `mlir/IR/OpDefinition.h`, and `mlir/Interfaces/SideEffectInterfaces.h`. Generated includes are produced from `ROCDLOps.td`.

## Integration points
Clients include this file to register, parse, construct, or inspect ROCDL dialect operations and attributes. It integrates ROCDL with MLIR's LLVM dialect and bytecode/op interface infrastructure.

## Risks
The header depends on generated files being produced before compilation. Any mismatch between `ROCDLOps.td` declarations and the include macro sequence here would break generated class availability.

## Test/build signals
Successful compilation of users including this header is the direct build signal. ROCDL dialect parser/printer and LLVM translation tests indirectly validate the generated classes exposed here.
