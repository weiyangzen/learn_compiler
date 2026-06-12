# Research: sources/llvm-project/mlir/include/mlir/Dialect/LLVMIR/VCIXDialect.h

## Purpose
Provides the public C++ include for the VCIX dialect, which models SiFive Vector Coprocessor Interface operations on top of the LLVM dialect.

## Important APIs/data structures
- Includes generated VCIX attribute classes, operation classes, and dialect declarations.
- Pulls in bytecode, LLVM dialect, core dialect/op-definition, and side-effect interfaces.
- Documents VCIX as an extension mechanism for RISC-V vector coprocessor operations.

## Control flow
The header has no runtime control flow. It follows the generated MLIR dialect include pattern using `GET_ATTRDEF_CLASSES` and `GET_OP_CLASSES`.

## Dependencies
Depends on generated includes from `VCIXOps.td` and on LLVM dialect support. Bytecode and side-effect interfaces are available to generated operations even though this file does not declare operations itself.

## Integration points
Clients include this header to use VCIX dialect types, attributes, operations, or registration. The dialect depends on `LLVM::LLVMDialect` and is intended to lower to RISC-V VCIX LLVM intrinsics.

## Risks
Generated include ordering must match TableGen output. The dialect is target-specific, so accidental use in non-RISC-V/VCIX contexts could leave operations without valid LLVM intrinsic lowering.

## Test/build signals
Successful generation and compilation of `VCIXOps*.inc` files is the build signal. Parser/printer and LLVM translation tests for VCIX ops validate the public header indirectly.
