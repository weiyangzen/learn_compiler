# Research: sources/llvm-project/mlir/lib/Conversion/TensorToSPIRV/TensorToSPIRVPass.cpp

## Purpose
This file implements the Tensor-to-SPIR-V conversion pass.

## Important APIs/data structures
The pass class is `ConvertTensorToSPIRVPass`, derived from generated `ConvertTensorToSPIRVPassBase`. It uses `spirv::lookupTargetEnvOrDefault`, `SPIRVConversionTarget`, `SPIRVConversionOptions`, `SPIRVTypeConverter`, and `RewritePatternSet`.

## Control Flow
`runOnOperation` obtains the target environment, creates a SPIR-V conversion target, configures type conversion options from pass flags for sub-32-bit scalar and unsupported float emulation, populates Arith, Func, Tensor, and builtin Func-to-SPIR-V patterns, then applies partial conversion.

## Dependencies
The pass depends on ArithToSPIRV, FuncToSPIRV, TensorToSPIRV, SPIR-V dialect, SPIR-V conversion infrastructure, and generated pass declarations.

## Integration Points
This pass packages the tensor extraction lowering with companion conversions needed to make surrounding IR SPIR-V legal.

## Risks
The Tensor-specific pattern set is small and uses a fixed 64-byte threshold. Partial conversion failure can come from Tensor operations other than the supported `tensor.extract` form or from target-environment type restrictions.

## Test/build signals
Tests should vary target environment and emulation flags, and verify successful conversion of supported `tensor.extract` cases plus failure diagnostics for unsupported tensors. Build requires generated pass declarations and SPIR-V conversion libraries.
