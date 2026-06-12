# Research: sources/llvm-project/mlir/include/mlir/Dialect/Quant/Utils/FakeQuantSupport.h

## Purpose
Declares utilities for converting TFLite-style FakeQuant attributes into Quant dialect uniform quantized types.

## Important APIs/Data Structures
Exports two overloads of `fakeQuantAttrsToType`: one returns `UniformQuantizedType` for per-layer attributes, and one returns `UniformQuantizedPerAxisType` for per-channel attributes. Inputs include `Location`, `numBits`, ranges, `narrowRange`, expressed type, signedness, and quantized dimension for per-axis conversion.

## Control Flow
Conversion applies legacy FakeQuant rules: infer storage type from bit count/signedness, promote sub-8-bit storage, narrow the lower bound if requested, nudge min/max so zero is exactly representable, and handle min=max=0 as zero scale/zero point.

## Dependencies
Depends on `QuantTypes.h` for uniform quantized type classes and MLIR `Location`/`Type` declarations through included headers.

## Integration Points
Used by importers or QAT pipelines that translate FakeQuant-like training hints into Quant dialect types.

## Risks
The header explicitly encodes TFLite-specific legacy behavior rather than generic quantization policy. Changing nudge or narrow-range semantics can alter trained-model numerical assumptions.

## Test/Build Signals
Build signal is successful compilation of utility implementation and clients. Tests should cover signed/unsigned, narrow range, sub-8-bit promotion, min=max=0, invalid ranges, and per-channel array-size mismatches.
