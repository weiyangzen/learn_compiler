# Research: sources/llvm-project/mlir/lib/Target/LLVMIR/Dialect/VCIX/VCIXToLLVMIRTranslation.cpp

## Purpose

This file implements LLVM IR export registration and generated conversion dispatch for the VCIX dialect. It primarily supports translating VCIX operations into RISC-V LLVM intrinsics, with local helpers for vector-length and xlen handling used by the generated conversion include.

## Important APIs/data structures

- `getXlenType` infers the LLVM integer xlen type from an opcode integer attribute's bit width.
- `createVL` returns a vector length value for VCIX intrinsics, either by truncating/extending an explicit VL for scalable vectors or by materializing a fixed-vector length constant.
- `VCIXDialectLLVMIRTranslationInterface` implements `LLVMTranslationDialectInterface`.
- `convertOperation` includes `mlir/Dialect/LLVMIR/VCIXConversions.inc`.
- Registration overloads attach the interface to `vcix::VCIXDialect`.

## Control Flow

The conversion interface dispatches through generated code included in `convertOperation`. The helper `createVL` first checks whether an explicit `vl` value was supplied; if so, it asserts scalable-vector use and adjusts the value to xlen. Otherwise, it asserts a one-dimensional fixed vector and builds an MLIR/LLVM constant with the fixed vector length. If no generated conversion case matches an operation, `convertOperation` returns failure.

## Dependencies

The file depends on `VCIXDialect.h`, builtin attributes and operations, `ModuleTranslation`, LLVM IR builder, and RISC-V intrinsic definitions. It uses `mlir::LLVM::detail::createIntrinsicCall` and `getLLVMConstant` from LLVM dialect target utilities, plus generated `VCIXConversions.inc`.

## Integration Points

`registerVCIXDialectTranslation` inserts the VCIX dialect and attaches the export interface. During LLVM IR export, generated VCIX conversion code can call the helper functions in this file to assemble intrinsic operands. The output is intended for LLVM's RISC-V intrinsic and vector backend paths.

## Risks

The helper assertions encode assumptions: explicit VL is required for scalable vectors, absent VL is valid only for rank-1 fixed vectors, and xlen is inferred from opcode attribute type width. Badly formed or verifier-bypassing operations can trip assertions rather than produce graceful diagnostics. Since most conversion logic is generated, changes in TableGen conversion patterns may rely on these helpers' exact names and semantics.

## Test/build signals

Build requires `MLIRVCIXConversionsIncGen`. Tests should cover generated intrinsic conversion for operations using explicit scalable VL, fixed-vector VL constants, opcode widths for RV32/RV64-like behavior, and failure behavior for unsupported VCIX operations.
