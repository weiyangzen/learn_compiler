# Research: sources/llvm-project/mlir/lib/Dialect/Quant/Transforms/StripFuncQuantTypes.cpp

## Purpose
This file implements a pass that removes Quant types from function boundaries by converting them to their storage types and inserting `quant.scast` materializations.

## Important APIs/data structures
Important APIs include `QuantizedTypeConverter::convertQuantizedType`, `convertTensorType`, `materializeConversion`, its constructor registrations, and `StripFuncQuantTypes::runOnOperation`. Key data structures are `QuantizedType`, `TensorType`, `StorageCastOp`, `TypeConverter`, `ConversionTarget`, `ModuleOp`, and Func conversion patterns for functions, returns, and calls.

## Control Flow
The converter maps scalar quantized types to storage types and tensor element quantized types to tensors with storage elements. Source and target materializations are both `quant.scast`. The pass marks `func.func`, `func.return`, and `func.call` dynamically legal only when the converter considers them legal, registers standard function, return, and call conversion patterns, and applies partial conversion to the module.

## Dependencies
The implementation depends on Func IR, Func transform conversion helpers, Quant IR/types, generated Quant transform pass declarations, pattern rewriting, and dialect conversion.

## Integration Points
This pass is used when external function ABI boundaries or downstream dialects cannot expose Quant element types. It keeps Quant semantics inside bodies by inserting storage casts at conversion boundaries.

## Risks
The pass only targets function, return, and call operations, so other symbol-like or region boundary ops with Quant types are not handled. Partial conversion allows unrelated illegal Quant uses to remain. Materialization through `quant.scast` requires later handling or legality for storage casts.

## Test/build signals
Tests should cover function argument/result conversion for scalar and tensor Quant types, call/return operand/result updates, inserted `quant.scast` materializations, and preservation of non-Quant function types. Build signals include generated `StripFuncQuantTypes` pass definitions and func conversion linkage.
