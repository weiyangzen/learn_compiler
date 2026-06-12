# Research: sources/llvm-project/mlir/lib/Conversion/ComplexToROCDLLibraryCalls/ComplexToROCDLLibraryCalls.cpp

## Purpose
Lowers selected Complex dialect operations to ROCm OCML-style library calls and rewrites power variants into forms expressible by supported calls.

## Important APIs/data structures
`ComplexOpToROCDLLibraryCalls<Op, FloatTy>` matches result element type and emits a private function declaration plus `func.call`. `PowOpToROCDLLibraryCalls` rewrites `pow(z,w)` as `exp(w * log(z))`. `PowiOpToROCDLLibraryCalls` converts an integer exponent to a complex floating exponent, then creates `complex.pow`.

## Control Flow
Pattern population first registers `powi` and `pow` rewrites, then maps f32/f64 operations to symbols such as `__ocml_cabs_f32`, `__ocml_ccos_f64`, `__ocml_cexp_f32`, and `__ocml_ctanh_f64`. The pass marks Arith and Func legal, keeps `complex.create` and `complex.mul` legal for intermediate rewrites, marks target Complex ops illegal, and applies partial conversion.

## Dependencies
Uses Arith for integer-to-float exponent conversion and constants, Complex dialect for intermediate operations, Func for declarations/calls, type utilities, and dialect conversion.

## Integration Points
Fits GPU/ROCDL pipelines before further lowering to device ABI calls. It complements lowerings that later translate Func calls or link OCML symbols.

## Risks
Only f32/f64 operations are converted. `pow` and `powi` require follow-up conversion because they expand through other Complex ops before becoming library calls. Signature reuse for existing symbols is not deeply validated.

## Test/build signals
Tests should check each OCML mapping, f32/f64 dispatch, `pow` and `powi` multi-step rewrites, vector/shaped exponent handling for `powi`, and failure for unsupported element types.
