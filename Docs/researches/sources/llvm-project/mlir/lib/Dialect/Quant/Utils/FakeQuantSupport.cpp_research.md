# Research: sources/llvm-project/mlir/lib/Dialect/Quant/Utils/FakeQuantSupport.cpp

## Purpose
This file converts fake-quantization attributes such as bit width, real min/max ranges, narrow-range flags, and signedness into uniform Quant dialect types.

## Important APIs/data structures
Important APIs include `getDefaultStorageParams`, `getNudgedScaleAndZeroPoint`, and overloads of `mlir::quant::fakeQuantAttrsToType` for per-tensor and per-axis quantization. Key data structures are `UniformQuantizedType`, `UniformQuantizedPerAxisType`, `IntegerType`, `QuantizationFlags`, real min/max arrays, and storage min/max bounds.

## Control Flow
Storage parameter selection maps requested bit widths up to 8, 16, or 32 bits to integer storage types and signed or unsigned qmin/qmax values, then applies narrow-range by incrementing qmin. Scale is computed from `(rmax - rmin) / (qmax - qmin)`, and zero point is derived from the lower-error min or max equation, clamped to qmin/qmax, and rounded. Degenerate real ranges use scale `1.0` and qmin as zero point. Per-axis conversion repeats the same computation for each min/max pair after checking matching array lengths.

## Dependencies
The file depends on Quant types and fake-quant utility declarations, MLIR diagnostics/location support, integer types, numeric limits, rounding, and absolute-value math.

## Integration Points
Importers or legalization passes for fake-quant-like operations can call these helpers to materialize MLIR Quant types that downstream Quant passes understand.

## Risks
Only storage widths up to 32 bits are supported, using hard-coded TFLite-style bucketed storage widths. The nudge strategy shifts the range to include zero without changing scale, so values near the original range edge can later clamp. Degenerate ranges collapse all values to qmin/zero behavior.

## Test/build signals
Tests should cover signed and unsigned 8/16/32-bit mappings, narrow range, unsupported bit widths, degenerate min/max ranges, per-axis size mismatches, and expected scale/zero-point nudging for ranges that do and do not include zero.
