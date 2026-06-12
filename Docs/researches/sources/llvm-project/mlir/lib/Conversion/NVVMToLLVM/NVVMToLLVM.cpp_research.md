# Research: sources/llvm-project/mlir/lib/Conversion/NVVMToLLVM/NVVMToLLVM.cpp

## Purpose
This file lowers NVVM operations that are not supported directly in core LLVM dialect conversion. Its main behavior converts PTX-builder-interface operations into LLVM-compatible generated PTX/inline assembly forms.

## Important APIs/data structures
- `PtxLowering` is an `OpInterfaceRewritePattern<BasicPtxBuilderInterface>`.
- `BasicPtxBuilderInterface` supplies `hasIntrinsic`, `getPtx`, and `getAsmValues`.
- `PtxBuilder` receives the operation, rewriter, and manual mapping flag, then inserts operands and builds the replacement operation.
- `ConvertNVVMToLLVMPass` declares dependent LLVM and NVVM dialects, marks LLVM legal, populates patterns, and applies partial conversion.
- `populateNVVMToLLVMConversionPatterns` registers `PtxLowering`.
- `NVVMToLLVMDialectInterface` integrates the pattern population with generic ConvertToLLVM flows.

## Control Flow
`PtxLowering` rejects operations that already have intrinsic lowering. For remaining PTX builder ops, it gathers assembly operands and modifiers, constructs a `PtxBuilder`, inserts each value, and delegates replacement to `buildAndReplaceOp`. The pass runs this pattern set under a conversion target where LLVM dialect is legal.

## Dependencies
The file depends on ConvertToLLVM interfaces, LLVM common pattern support, Func ops, LLVM dialect/types, NVVM dialect interfaces and PTX builder utilities, MLIR pattern/pass infrastructure, type utilities, and LLVM debug logging.

## Integration Points
The dialect interface is registered with `registerConvertNVVMToLLVMInterface`, enabling the NVVM dialect to contribute its conversion patterns in broader LLVM conversion pipelines. It is naturally downstream of NVGPU-to-NVVM conversion for operations that are expressed through NVVM PTX builder interfaces.

## Risks
Operations with intrinsic lowering are intentionally skipped, so downstream legality must account for them elsewhere. Correctness relies on each NVVM operation's `getAsmValues` and PTX string implementation. Manual mapping mistakes in operand modifiers or constraints can produce invalid PTX even if MLIR conversion succeeds.

## Test/build signals
Tests should include NVVM ops that implement `BasicPtxBuilderInterface` and lack intrinsic lowering, checking generated LLVM/inline-assembly style output. Build signals include successful generated pass inclusion and linkage against NVVM and LLVM dialect libraries.
