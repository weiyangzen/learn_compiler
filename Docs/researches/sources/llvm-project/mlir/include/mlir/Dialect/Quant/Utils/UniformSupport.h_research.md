# Research: sources/llvm-project/mlir/include/mlir/Dialect/Quant/Utils/UniformSupport.h

## Purpose
Declares helper classes for converting expressed values and attributes to uniform quantized representations.

## Important APIs/Data Structures
`ExpressedToQuantizedConverter` maps scalar/vector/tensor expressed types to containers with quantized element types. `UniformQuantizedValueConverter` quantizes `APFloat` values to `APInt`/int64 using scale, zero point, clamps, storage width, and signedness. `UniformQuantizedPerAxisValueConverter` quantizes `ElementsAttr` using per-axis scales/zero-points.

## Control Flow
Conversion first validates/records the expressed element type, then replaces element types or quantizes values. The value converter uses a fast path for f32 to i8/u8 with nearest-ties-away rounding and a generic APFloat path otherwise. Per-axis conversion selects a chunk converter by quantization dimension.

## Dependencies
Depends on Quant types, builtin MLIR types, attributes, and LLVM APFloat/APInt/APSInt support.

## Integration Points
Used by constant materialization, import/export utilities, and rewrite passes that need reference quantization of attributes.

## Risks
The converter is a reference implementation, not optimized except for one f32-to-8-bit path. Rounding mode is fixed in the class, and per-axis conversion assumes scale/zero-point count matches the quantized dimension size.

## Test/Build Signals
Tests should compare known float-to-int quantization cases, clamp boundaries, signed versus unsigned behavior, f32 fast path parity with generic logic, and per-axis DenseFPElementsAttr conversion.
