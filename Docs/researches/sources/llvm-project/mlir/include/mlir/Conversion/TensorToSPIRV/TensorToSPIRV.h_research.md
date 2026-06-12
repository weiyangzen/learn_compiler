# Research: sources/llvm-project/mlir/include/mlir/Conversion/TensorToSPIRV/TensorToSPIRV.h

## Purpose

`TensorToSPIRV.h` declares pattern population for converting Tensor dialect operations directly to SPIR-V operations.

## Important APIs and Data Structures

The key API is `populateTensorToSPIRVPatterns(const SPIRVTypeConverter &, int64_t byteCountThreshold, RewritePatternSet &)`. Important structures are `SPIRVTypeConverter`, `RewritePatternSet`, and the byte-count threshold controlling direct tensor lowering.

## Control Flow

Clients configure SPIR-V type conversion, choose a byte threshold, populate patterns, and run dialect conversion. The threshold limits direct tensor-to-SPIR-V conversion to small tensors that can be inlined as local data arrays.

## Dependencies

The header includes `mlir/Transforms/DialectConversion.h`. Semantic dependencies include Tensor, SPIR-V, SPIR-V type conversion, and local variable generation in SPIR-V lowering.

## Integration Points

The patterns are used by the Tensor-to-SPIR-V pass declared in `TensorToSPIRVPass.h`, usually alongside other SPIR-V conversions.

## Risks

Direct tensor lowering can increase register pressure because it may create local variables. Threshold choice affects performance and legality. Type emulation options in the pass must agree with the target SPIR-V environment.

## Test and Build Signals

Build signals include pattern API compilation with SPIR-V type converter declarations. Test signals include small tensor constants/ops converting to SPIR-V and larger tensors staying on buffer-oriented paths when over threshold.
