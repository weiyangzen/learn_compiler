# Research: sources/llvm-project/mlir/lib/Conversion/MathToROCDL/MathToROCDL.cpp

## Purpose
This file lowers Math dialect and selected Arith floating-point operations to ROCm OCML calls and ROCDL operations for AMD GPU targets.

## Important APIs/data structures
`populateOpPatterns` registers vector scalarization and `OpToFuncCallLowering` for f32/f64/f16 OCML symbols. `ClampFOpConversion` lowers `math.clampf` to `ROCDL::FMed3Op` when the chipset supports it. The public API is `populateMathToROCDLConversionPatterns`, which accepts an optional `amdgpu::Chipset`.

## Control flow
The pass parses the optional chipset string, constructs a data-layout-aware `LLVMTypeConverter`, populates ROCm patterns, and applies partial conversion with Builtin, Func, Vector, LLVM, and ROCDL dialects legal. Pattern population maps many math ops to `__ocml_*` functions and adds `ClampFOpConversion` only for chipset major version 9 or newer.

## Dependencies
The file depends on GPUCommon lowering helpers, LLVM lowering options/type converter/vector patterns, AMDGPU chipset utilities, Func, LLVM, ROCDL, Math, Vector, Builtin, PatternMatch, Pass, DialectConversion, and debug logging.

## Integration points
This conversion is part of ROCm GPU lowering pipelines and expects downstream device linking against OCML. It intentionally leaves some operations to generic Math-to-LLVM lowering, as documented by comments in the population function. The `chipset` pass option controls whether the hardware `fmed3` clamp pattern is available.

## Risks
The source contains a comment typo referencing `math::CgPopOp`, but the intent is likely `CtPopOp`; comments may drift from actual coverage. f32 `exp` and `log` are left to Math-to-LLVM while f64/f16 use OCML calls, so pipeline ordering affects final IR. `ClampFOpConversion` only supports f16/f32 and relies on converted result type handling for multidimensional vectors. Invalid chipset strings fail the pass.

## Test/build signals
Tests should cover OCML symbol selection for f16/f32/f64, arith `remf`, chipset-gated clamp conversion, invalid chipset failure, and the operations intentionally handled by MathToLLVM. Build signals require AMDGPU utils, ROCDL dialect, and GPUCommon helper symbols.
