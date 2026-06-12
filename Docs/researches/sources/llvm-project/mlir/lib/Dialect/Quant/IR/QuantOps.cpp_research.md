# Research: sources/llvm-project/mlir/lib/Dialect/Quant/IR/QuantOps.cpp

## Purpose
This file implements Quant dialect initialization, inlining legality, and custom verification/folding/type accessors for Quant cast operations.

## Important APIs/data structures
Important APIs include `QuantDialect::initialize`, `verifyPerAxisQuantization`, `verifySubChannelQuantization`, `verifyQuantizationOp`, `QuantInlinerInterface`, `DequantizeCastOp::verify/fold/getFloatType/getQuantizedType`, `QuantizeCastOp::verify/fold/getFloatType/getQuantizedType`, and `StorageCastOp::verify/fold/getIntegerType/getQuantizedType`. Key data structures are `QuantizedType`, `UniformQuantizedType`, `UniformQuantizedPerAxisType`, `UniformQuantizedSubChannelType`, tensor types, dense scale/zero-point tensors, and generated Quant ops.

## Control Flow
Dialect initialization registers Quant types and generated operations, attaches bytecode support, and marks Quant ops legal to inline. Cast verification checks expressed float type compatibility, then validates per-axis or sub-channel shape invariants when present. Per-axis verification requires tensor containers and checks ranked tensor axis bounds and scale count. Sub-channel verification requires ranked tensors, valid quantized dimensions, divisible nonzero dimension sizes, scale tensor rank equality, and expected scale shape derived from block sizes. Folding removes inverse `qcast/dcast` or `scast/scast` pairs when types prove they invert each other.

## Dependencies
The file depends on Quant bytecode hooks, Quant type storage detail, Quant IR/type headers, builtin types, pattern match utilities, type utilities, inlining utilities, and generated dialect/op `.inc` files.

## Integration Points
The verification hooks protect IR accepted by Quant transforms and lowerings. The fold hooks feed canonicalization and simplification. Bytecode and inlining interfaces are registered here as part of loading the Quant dialect.

## Risks
Sub-channel verification has several shape assumptions and rejects zero-sized tensor dimensions, which may surprise users expecting empty tensors to be representable. Fold legality for `qcast(dcast(x))` is stricter than `dcast(qcast(x))` because quantization parameters may differ. Verification relies on op type constraints from generated ODS for base input/result shape compatibility.

## Test/build signals
Tests should cover scalar rejection for per-axis/sub-channel quantization, dynamic and ranked tensor axis cases, sub-channel block-size divisibility and scale shape errors, inverse cast folding, bytecode interface registration, and inlining legality. Build signals include generated Quant op class inclusion.
