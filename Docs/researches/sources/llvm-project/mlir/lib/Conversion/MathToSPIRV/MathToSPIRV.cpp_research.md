# Research: sources/llvm-project/mlir/lib/Conversion/MathToSPIRV/MathToSPIRV.cpp

## Purpose
This file implements conversion patterns from Math dialect operations to SPIR-V dialect operations, including core, GLSL extended instruction, and OpenCL extended instruction forms.

## Important APIs/data structures
`CheckedElementwiseOpPattern` wraps SPIR-V elementwise conversion with source-type checks. Custom patterns implement `CopySignPattern`, `CountLeadingZerosPattern`, `ExpM1OpPattern`, `Log1pOpPattern`, `Log10OpPattern`, `PowFOpPattern`, `PowIOpPattern`, and `RoundOpPattern`. Utility functions validate supported scalar/1-D vector source types and build scalar/vector i32 constants. The public API is `populateMathToSPIRVPatterns`.

## Control flow
Pattern population registers core checks for `isinf`, `isnan`, `isfinite`, and `isnormal`; GLSL patterns for common transcendental and arithmetic operations; and OpenCL patterns for a broader math set including `atan2`, `erf`, `pow`, and `fpowi`. Custom expansions handle operations missing direct SPIR-V equivalents: `copysign` bitcasts and masks sign bits, shader `ctlz` uses `GLFindUMsb`, `expm1` uses `exp - 1`, `log1p` uses `log(1+x)`, GLSL `log10` multiplies by `1/log(10)`, `round` computes abs/floor/fraction and restores sign, and GLSL `powf` handles integer constant exponents for negative bases.

## Dependencies
The implementation depends on SPIRV common pattern helpers, Math dialect ops, SPIR-V ops and conversion/type converter, builtin types, matchers, type utilities, dialect conversion, `STLExtras`, `TypeSwitch`, and `formatv`.

## Integration points
`MathToSPIRVPass.cpp` consumes `populateMathToSPIRVPatterns` with an environment-aware `SPIRVTypeConverter`. Pattern availability interacts with SPIR-V target environment capabilities, especially Shader capability for the GLSL `ctlz` fallback. The output expects later SPIR-V serialization/legalization stages to handle extended instruction sets.

## Risks
Only scalars and non-scalable rank-1 vectors are supported; matrices, scalable vectors, and higher-rank vectors fail matching. Several expansions are approximations or have different edge-case behavior than dedicated operations. The GLSL `PowFOpPattern` has careful special handling for negative bases only when the exponent is an integer constant; otherwise it falls back to `exp(y*log(x))`. `RoundOpPattern` emits a `math::CopySignOp` after producing SPIR-V ops, relying on another pattern in the same conversion to clean it up.

## Test/build signals
Tests should cover source type rejection, core/GLSL/OpenCL mappings, target-environment capability checks, `ctlz` zero/one behavior, negative-base pow with odd/even vector masks, and cleanup of `math.copysign` introduced by round lowering. Build signals require SPIR-V conversion and dialect symbols.
