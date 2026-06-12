# Research: sources/llvm-project/mlir/lib/Dialect/Quant/Transforms/NormalizeQuantTypes.cpp

## Purpose
This file implements a pass that rewrites representable sub-channel quantized tensor element types into simpler per-tensor or per-axis Quant types.

## Important APIs/data structures
Important APIs include `isConvertibleToPerTensor`, `isConvertibleToPerAxis`, `NormalizedQuantTypesConverter`, `ConvertGenericOpwithSubChannelType`, and `NormalizeQuantTypes::runOnOperation`. Key data structures are `UniformQuantizedSubChannelType`, `UniformQuantizedType`, `UniformQuantizedPerAxisType`, `TensorType`, `TypeConverter`, `ConversionTarget`, function signature conversion patterns, and generic operation cloning.

## Control Flow
The type converter examines tensor element types. If a sub-channel type has exactly one scale element, it creates a per-tensor uniform type. If the scale tensor has exactly one dimension with size other than one, it creates a per-axis type using that dimension and all dense scale/zero-point values. The pass marks function ops and unknown ops legal only when their signatures, operands, results, and regions are legal under the converter, then applies full conversion with function conversion and a generic operation rewrite pattern that clones operations with converted result types and converted region types.

## Dependencies
The file depends on Func IR, Func conversion utilities, Quant IR/types, generated Quant transform pass declarations, dialect conversion, and LLVM small-vector helpers.

## Integration Points
This pass simplifies Quant type forms before later lowering or backend-specific handling. It preserves operation structure while changing type signatures, operands, results, and regions through MLIR conversion infrastructure.

## Risks
The per-axis conversion chooses the first non-one scale tensor dimension and flattens all dense values, so it assumes the scale tensor shape encodes a true per-axis scheme. Generic operation cloning must preserve properties, regions, successors, and attributes; operation-specific invariants may still fail if type conversion changes semantic meaning. Full conversion can fail if any operation or region type remains illegal.

## Test/build signals
Tests should cover sub-channel-to-per-tensor and sub-channel-to-per-axis conversions, nonconvertible sub-channel types left unchanged, function signature conversion, region argument/result conversion, and failure cases for illegal operations. Build signals include generated `NormalizeQuantTypes` pass definitions and func conversion utility linkage.
