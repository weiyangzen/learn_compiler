# Research: sources/rust/compiler/rustc_codegen_cranelift/src/codegen_f16_f128.rs

## Purpose
This module implements fallback codegen for operations on `f16` and `f128` that Cranelift backends do not fully lower natively. It uses compiler-builtins/libm calls and bit manipulation to support conversions, comparisons, arithmetic, negation, abs, copysign, fma, min, and max.

## Important APIs and Data Structures
- `f16_to_f32`, `f32_to_f16`, and private `f16_to_f64`/`f64_to_f16` implement common half-precision conversions.
- `maybe_with_f16_to_f32` and `maybe_with_f16_to_f32_pair` temporarily widen `f16` operands around an operation.
- `fcmp` supports comparisons for `F16`, `F32`, `F64`, and `F128`.
- `codegen_f128_binop` emits `__addtf3`, `__subtf3`, `__multf3`, and `__divtf3`.
- `neg_*`, `abs_*`, and `copysign_*` implement bit-level sign manipulation.
- `codegen_cast` handles all casts involving `F16`/`F128`.

## Control Flow
Half conversions use compiler-builtins helpers, with Darwin x86_64 adapting `f16` argument/return ABI through `i16` bitcasts. F16 comparisons widen to f32, while F128 comparisons call `__eqtf2`/`__lttf2`-style helpers and compare the integer result against zero. F128 arithmetic lowers to libcall names. Casts choose direct half helpers, F128 conversion libcalls, integer widening for small integer inputs, and saturation/NaN handling for F128-to-integer conversions.

## Dependencies
The module depends on `FunctionCx::lib_call`, ABI parameter helpers from `abi::lib_call_arg_param`, `compiler_builtins::CMP_RESULT_TY`, Cranelift bitcast/integer instructions, and target architecture information from rustc target specs.

## Integration Points
`cast.rs` delegates F16/F128 casts here. `base.rs` uses `neg_f16`/`neg_f128` for unary negation. Numeric/binop and intrinsic code can use the comparison, fma, min, max, abs, and copysign helpers. Runtime availability of compiler-builtins symbols is required.

## Risks
Libcall naming and ABI signatures are target-sensitive. Darwin x86_64 half-precision handling is explicitly special-cased. F128 small-integer conversion has manual clamping and NaN handling. Unsupported compiler-builtins on some Windows GNU/MSVC combinations are guarded but still a portability risk.

## Test/Build Signals
Tests should cover F16/F128 casts, comparisons including NaN, arithmetic, min/max, fma, abs/neg/copysign, and target-specific ABI behavior. Linker errors for builtin names or wrong floating-point results indicate regressions.
