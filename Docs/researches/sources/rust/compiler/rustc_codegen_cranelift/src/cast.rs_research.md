# Research: sources/rust/compiler/rustc_codegen_cranelift/src/cast.rs

## Purpose
This module provides numeric cast helpers used by MIR cast lowering and related arithmetic paths. It handles integer extension/truncation, integer-float conversions, float-float conversions, saturation behavior, and routes around Cranelift backend gaps for `f16`, `f128`, and `i128`.

## Important APIs and Data Structures
- `clif_intcast` performs no-op, sign/zero extension, or integer reduction.
- `clif_int_or_float_cast` is the main cross-kind cast implementation.
- It operates on Cranelift `Value` and `Type` plus explicit source and destination signedness booleans.
- It uses `codegen_f16_f128` for unsupported wide/half precision cases and `FunctionCx::lib_call` for compiler-rt style helpers.

## Control Flow
The main cast function first delegates any cast involving `F16`/`F128` when native Cranelift support is insufficient. Integer-to-integer casts use `clif_intcast`. Integer-to-float uses native Cranelift instructions except `i128`, which uses `__float*ti*f` libcalls. Float-to-integer uses compiler helpers for `i128`, a widened/clamped path for `i8`/`i16`, or Cranelift saturating conversions for larger integer types, with optional NaN-to-zero behavior depending on rustc options. Float-to-float uses promote/demote instructions where supported.

## Dependencies
The file depends on Cranelift integer/float conversion instructions, local type helpers such as `type_zero_value`, ABI/libcall construction from `abi`, and `codegen_f16_f128` for precision-specific fallbacks.

## Integration Points
`base.rs` uses `clif_int_or_float_cast` for MIR `Rvalue::Cast`. Numeric and intrinsic modules can also rely on these helpers for conversion semantics. The libcall names must match symbols declared or provided by compiler-builtins and runtime libraries.

## Risks
Cast semantics are language-defined and easy to get subtly wrong, especially signedness, small integer saturation, NaN handling, and `i128` conversions. The conditional `saturating_float_casts` option changes behavior. Libcall ABI signatures must match target conventions.

## Test/Build Signals
Relevant tests include integer truncation/extension, signed and unsigned float casts, NaN casts, `i128` to/from float, `f16`/`f128` conversions, and targets where compiler-builtins ABI differs. Runtime numeric mismatches are the primary signal.
