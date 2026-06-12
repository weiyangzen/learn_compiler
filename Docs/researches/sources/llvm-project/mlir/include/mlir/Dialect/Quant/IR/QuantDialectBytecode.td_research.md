# Research: sources/llvm-project/mlir/include/mlir/Dialect/Quant/IR/QuantDialectBytecode.td

## Purpose
Defines Quant dialect bytecode encodings for quantized types.

## Important APIs/Data Structures
Introduces `DoubleAPFloat`, `DoubleAPFloatList`, and dialect type encodings for `AnyQuantizedType`, `AnyQuantizedTypeWithExpressedType`, `CalibratedQuantizedType`, `UniformQuantizedType`, `UniformQuantizedPerAxisType`, and `UniformQuantizedSubChannelType`. `QuantDialectTypes` assigns marker order for bytecode compatibility.

## Control Flow
Bytecode read/write flow is declarative: fields are serialized in the listed order, with custom builders where bytecode field order differs from C++ constructor order. `AnyQuantizedType` selects a shorter form when no expressed type exists.

## Dependencies
Includes builtin dialect bytecode and bytecode base definitions. References Quant C++ types and helpers such as `readDoubleAPFloat` and APFloat writing.

## Integration Points
Used by generated Quant bytecode reader/writer code so MLIR bytecode can round-trip Quant types compactly.

## Risks
The marker order must remain stable for compatibility. Builder-order differences in per-axis and sub-channel types are high-risk because field swaps can deserialize valid bytecode into semantically wrong types.

## Test/Build Signals
Build signal is generation of `MLIRQuantDialectBytecodeIncGen`. Tests should round-trip all Quant type variants through bytecode, especially optional expressed type, per-axis scale/zero-point arrays, and sub-channel dimensions/block sizes.
