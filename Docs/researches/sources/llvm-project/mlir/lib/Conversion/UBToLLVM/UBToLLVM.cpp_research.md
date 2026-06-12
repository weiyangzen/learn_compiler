# Research: sources/llvm-project/mlir/lib/Conversion/UBToLLVM/UBToLLVM.cpp

## Purpose
This file lowers UB dialect operations to LLVM dialect equivalents and registers a ConvertToLLVM dialect interface for UB.

## Important APIs/data structures
Important classes are `PoisonOpLowering`, `UnreachableOpLowering`, `UBToLLVMConversionPass`, and `UBToLLVMDialectInterface`. Public APIs include `mlir::ub::populateUBToLLVMConversionPatterns` and `mlir::ub::registerConvertUBToLLVMInterface`. It uses `LLVMTypeConverter`, `LLVMConversionTarget`, `ConvertOpToLLVMPattern`, `LLVM::PoisonOp`, and `LLVM::UnreachableOp`.

## Control Flow
`PoisonOpLowering` only converts `ub.poison` when its value attribute is `ub::PoisonAttr`, converts the result type with the LLVM type converter, and emits `llvm.poison`. `UnreachableOpLowering` replaces `ub.unreachable` with `llvm.unreachable`. The pass configures LLVM lowering options, optionally overrides index bitwidth, populates UB patterns, and applies partial conversion. The dialect interface loads LLVM dialect and contributes UB patterns to generic LLVM conversion.

## Dependencies
The file depends on ConvertToLLVM interfaces, LLVM common conversion target/patterns, LLVM dialect, UB dialect, type utilities, and pass infrastructure.

## Integration Points
It works both as a standalone pass and as an extension registered on the UB dialect for broader ConvertToLLVM pipelines.

## Risks
Only poison values represented by `ub::PoisonAttr` are converted by the poison pattern. Incorrect index bitwidth options could affect type conversion consistency with surrounding LLVM lowering.

## Test/build signals
Tests should verify direct lowering of `ub.poison` and `ub.unreachable`, failure for unsupported poison payloads, index-bitwidth option behavior, and use through the ConvertToLLVM dialect interface.
