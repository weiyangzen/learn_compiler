# Research: sources/llvm-project/mlir/lib/Conversion/SPIRVCommon/Pattern.h

## Purpose
This header provides a reusable SPIR-V conversion pattern for elementwise unary, binary, and ternary operations.

## Important APIs/data structures
`spirv::ElementwiseOpPattern<Op, SPIRVOp>` derives from `OpConversionPattern<Op>`. It uses the active type converter to convert the result type and replaces the source op with the target SPIR-V op using adaptor operands.

## Control Flow
`matchAndRewrite` asserts at most three operands, converts the source op result type, checks unsigned-op bitwidth-emulation constraints, then emits `SPIRVOp`. On failed type conversion it reports match failure; on unsupported unsigned emulation it emits an operation error.

## Dependencies
The header depends on SPIR-V enums, SPIR-V operation traits, MLIR type utilities, dialect conversion, and LLVM format utilities.

## Integration Points
Conversion libraries can include this header to define compact elementwise lowerings from dialect-specific arithmetic-like ops into SPIR-V ops. `ConvertLaunchFuncToLLVMCalls.cpp` includes it, though that file mainly uses SPIR-V-to-LLVM type conversion.

## Risks
Unsigned operations whose result type changes, except index element cases, are rejected because bitwidth emulation is not implemented in this generic pattern. The pattern assumes a single result through `op.getType()`.

## Test/build signals
Tests should instantiate the template through concrete conversions and verify type conversion, operand forwarding, and unsigned narrowing/widening rejection. Header build coverage comes from all conversion libraries that include it.
