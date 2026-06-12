# Research: sources/llvm-project/mlir/lib/Conversion/MathToLLVM/MathToLLVM.cpp

## Purpose
This file lowers Math dialect operations to LLVM dialect operations, LLVM math intrinsics, or small LLVM-dialect expression sequences. It also registers a convert-to-LLVM dialect interface for Math.

## Important APIs/data structures
Most simple mappings use `VectorConvertToLLVMPattern` aliases with `arith::AttrConvertFastMathToLLVM`. `ConstrainedVectorConvertToLLVMPattern` selects regular or constrained FMA lowering based on rounding-mode attributes. `IntOpWithFlagLowering` maps integer ops requiring an extra boolean flag, such as ctlz/cttz/absi. Custom patterns handle `sincos`, `expm1`, `log1p`, `rsqrt`, `isnan`, and `isfinite`. The public API is `populateMathToLLVMConversionPatterns`, plus `registerConvertMathToLLVMInterface`.

## Control flow
The pass constructs an `LLVMTypeConverter`, populates patterns, creates an `LLVMConversionTarget`, and applies partial conversion. Pattern population optionally enables approximate `log1p` lowering to `log(1+x)`, then registers a broad set of direct and custom lowerings. Custom vector paths use LLVM common helpers for multidimensional vectors that lower to LLVM arrays.

## Dependencies
The implementation uses Arith attribute conversion, ConvertToLLVM interfaces, LLVM common conversion targets/patterns/vector helpers, LLVM dialect ops, Math dialect ops, type utilities, pass infrastructure, and LLVM floating-point classification flags.

## Integration points
The `MathToLLVMDialectInterface` loads the LLVM dialect and contributes patterns to generic convert-to-LLVM pipelines. Fast-math flags and constrained FP attributes are preserved into LLVM attrs where patterns support them. The pass option `approximateLog1p` changes semantic precision by enabling an expansion rather than requiring a native op.

## Risks
Approximating `log1p` as `log(1+x)` can lose accuracy for small inputs. `expm1` and `rsqrt` are similarly expanded and may differ from target library edge-case behavior. Multi-dimensional vector lowering depends on LLVM array conversion support. Integer ops use a hard-coded false flag for poison/zero semantics, so changes in source op semantics would require updating this lowering.

## Test/build signals
Tests should cover direct intrinsic mappings, fast-math attr preservation, constrained vs unconstrained FMA, scalar/vector/multidimensional vector behavior, approximate `log1p` option behavior, and `isnan`/`isfinite` class masks. Build signals include successful linkage against LLVM common conversion and Arith attribute conversion.
