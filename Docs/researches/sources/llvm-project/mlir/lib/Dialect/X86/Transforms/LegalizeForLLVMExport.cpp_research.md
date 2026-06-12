# Research: sources/llvm-project/mlir/lib/Dialect/X86/Transforms/LegalizeForLLVMExport.cpp

## Purpose
This file provides conversion support that legalizes X86 dialect operations to LLVM dialect intrinsics for LLVM export.

## Important APIs/data structures
- `X86IntrinsicOpConversion` converts any op implementing `x86::X86IntrinsicOp` via `ConvertOpInterfaceToLLVMPattern`.
- `populateX86LegalizeForLLVMExportPatterns` registers the intrinsic conversion and maps `x86::amx::TileType` to `LLVM::LLVMX86AMXType`.
- `configureX86LegalizeForExportTarget` marks the X86 dialect illegal for conversion.
- `X86ToLLVMDialectInterface` implements `ConvertToLLVMPatternInterface`.
- `registerConvertX86ToLLVMInterface` attaches the conversion interface to `x86::X86Dialect`.

## Control Flow
During conversion, matched X86 intrinsic ops provide their LLVM intrinsic name and converted intrinsic operands. The pattern delegates to `LLVM::detail::intrinsicRewrite`. The conversion target treats all remaining X86 dialect ops as illegal, forcing successful rewriting before LLVM export.

## Dependencies
The file depends on ConvertToLLVM interfaces, LLVM common conversion target/pattern infrastructure, X86 dialect/transform headers, and pattern matching support.

## Integration Points
This is the bridge from X86 dialect IR to LLVM dialect IR. Dialect registration adds the conversion interface so generic convert-to-LLVM pipelines can discover the X86 legalization patterns automatically.

## Risks
The generic conversion assumes each X86 intrinsic op correctly implements `getIntrinsicName` and `getIntrinsicOperands`; operand ordering/type mistakes are not fixed here. Marking the whole dialect illegal means any op without a working conversion will fail export. AMX tile type conversion must match LLVM dialect expectations.

## Test/build signals
Tests should run convert-to-LLVM on representative AVX, AVX512, and AMX operations and verify emitted LLVM intrinsic ops/types. Negative tests should confirm unconverted X86 ops remain illegal.
