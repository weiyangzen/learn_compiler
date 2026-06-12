# Research: sources/llvm-project/mlir/include/mlir/Dialect/Quant/IR/QuantOps.td

## Purpose
Defines Quant dialect operations for quantization, dequantization, and storage reinterpretation.

## Important APIs/Data Structures
Declares `quant.dcast`, `quant.qcast`, and `quant.scast`. All are pure, shape-preserving scalar-or-tensor casts with verifiers and folders. Extra generated methods expose the relevant float, integer, or quantized element type for each op.

## Control Flow
`qcast` models expressed float to quantized value through scaling, zero-point addition, integer conversion, clamping, and reinterpretation. `dcast` models the reverse through storage reinterpretation, integer-to-float conversion, zero-point subtraction, and scale multiplication. `scast` only reinterprets bits between quantized type and signless integer storage type.

## Dependencies
Includes `QuantBase.td`, infer-type interface definitions, and side-effect interfaces.

## Integration Points
These ops are the Quant dialect surface consumed by lowerings, folders, canonicalizations, and passes such as lower-quant-ops and strip-func-quant-types.

## Risks
The ops intentionally leave rounding choices to lowering pipelines, so numerical behavior can differ by target. Shape, storage width, and per-axis/sub-channel integrity must be checked to avoid malformed quantized tensors.

## Test/Build Signals
TableGen generation plus C++ verifier/folder compilation are build signals. IR tests should cover valid casts, invalid shape mismatches, storage-width mismatches, folding, and lowering to arithmetic plus `quant.scast` boundaries.
