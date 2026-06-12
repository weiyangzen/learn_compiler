# Research: sources/llvm-project/mlir/include/mlir/Dialect/LLVMIR/VCIXOps.td

## Purpose
Defines the VCIX dialect and its core vector coprocessor operation wrappers.

## Important APIs/data structures
- `VCIX_Dialect` declares dialect name `vcix`, namespace `::mlir::vcix`, and dependency on `LLVM::LLVMDialect`.
- Type/attribute constraints include `VCIX_VectorOrScalar`, `VCIX_OpcodeAttr`, `VCIX_Register`, `VCIX_ImmAttr`, and `VCIX_VL`.
- `VCIX_Op` is the common op base over `LLVM_OpBase`.
- `VCIX_BinaryImmOp` models `v.iv`, a vector operation with immediate operand.
- `VCIX_BinaryOp` models `v.sv`, choosing vector-vector, integer-scalar, or float-scalar intrinsic forms based on operand type.

## Control flow
The TableGen definitions embed LLVM builder code. Both ops compute target XLEN from the opcode attribute, materialize opcode/immediate constants, construct a vector length with `createVL`, and call the appropriate RISC-V VCIX LLVM intrinsic. `VCIX_BinaryOp` branches on the LLVM operand type to choose `riscv_sf_vc_v_vv_se`, `riscv_sf_vc_v_xv_se`, or `riscv_sf_vc_v_fv_se`.

## Dependencies
Includes `mlir/IR/OpBase.td` and `mlir/Dialect/LLVMIR/LLVMOpBase.td`. The embedded builder code depends on LLVM module translation helpers such as `getXlenType`, `createVL`, and `createIntrinsicCall`.

## Integration points
Generated operation classes are exposed through `VCIXDialect.h`. The ops integrate MLIR syntax with LLVM's RISC-V intrinsic IDs, making VCIX a target-specific LLVM dialect extension.

## Risks
The builder selects intrinsic overloads from runtime LLVM types; incorrect type constraints or XLEN handling can produce invalid intrinsic calls. The immediate/opcode attributes may be i32 or i64, so sign/zero extension behavior must stay consistent with target XLEN.

## Test/build signals
TableGen generation of VCIX op classes and compilation of embedded LLVM builders are key build signals. Tests should cover vector-vector, integer-scalar, floating-scalar, and immediate forms with optional and explicit vector length operands.
