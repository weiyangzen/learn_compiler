# Research: sources/llvm-project/mlir/lib/Conversion/FuncToSPIRV/FuncToSPIRV.cpp

## Purpose
This file provides conversion patterns for lowering Func dialect operations inside SPIR-V conversion pipelines. It covers returns and direct calls, while builtin/function object conversion is delegated to SPIR-V conversion utilities used by the pass.

## Important APIs/data structures
The exported API is `mlir::populateFuncToSPIRVPatterns(const SPIRVTypeConverter &, RewritePatternSet &)`. Local pattern classes are `ReturnOpPattern` for `func::ReturnOp` and `CallOpPattern` for `func::CallOp`. Both are `OpConversionPattern` specializations and consume adaptor operands produced by `SPIRVTypeConverter`.

## Control flow
`ReturnOpPattern` rejects returns with more than one operand, lowers one operand to `spirv::ReturnValueOp`, and lowers zero operands to `spirv::ReturnOp`. `CallOpPattern` rejects calls with more than one result, converts a single result type through the type converter, then emits `spirv::FunctionCallOp` with converted operands and original attributes; no-result calls become `spirv::FunctionCallOp` with empty result types.

## Dependencies
The file depends on Func ops, SPIR-V ops, SPIR-V conversion utilities, SPIR-V layout utilities, and affine maps through included SPIR-V headers. It uses dialect conversion rather than DRR because type conversion is required.

## Integration points
`FuncToSPIRVPass.cpp` invokes `populateFuncToSPIRVPatterns` alongside builtin function-to-SPIR-V patterns. The patterns assume surrounding conversion has already made function signatures and symbol declarations compatible with SPIR-V, especially because multi-result functions are not handled here.

## Risks
Multiple return operands and multiple call results are intentionally unsupported and cause pattern failure. A failed result type conversion blocks call lowering. Attribute forwarding on calls is broad, so invalid attributes must be filtered or made legal by surrounding conversions.

## Test/build signals
Useful tests should cover zero- and one-result returns, zero- and one-result calls, failure for multiple returns/results, and type-converted call result types under target environment options such as scalar emulation.
