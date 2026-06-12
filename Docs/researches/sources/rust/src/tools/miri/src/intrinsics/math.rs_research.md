# Research: sources/rust/src/tools/miri/src/intrinsics/math.rs

## Purpose

`intrinsics/math.rs` handles Miri-supported scalar math intrinsics not handled by the core interpreter. It covers precise soft-float square root, fast floating arithmetic intrinsics, unchecked float-to-int conversion, host-backed unary transcendental functions, and `pow`/`powi` for f16/f32/f64, with f128 still incomplete for host-backed operations.

## Important APIs/Data Structures

- `EvalContextExt::emulate_math_intrinsic` dispatches by intrinsic name and returns `EmulateItemResult`.
- `sqrt` reads one operand and delegates to `math::sqrt_op`.
- `is_host_unary_float_op` parses names such as `sinf32`, `logf64`, and `exp2f16`.
- `pow_intrinsic` and `powi_intrinsic` implement host-backed power functions with fixed-value shortcuts, random ULP error, and NaN adjustment.
- It uses `HostUnaryFloatOp`, `HostFloatOperation`, `IeeeExt`, and `host_unary_float_op` from `math.rs`.

## Control Flow

The dispatcher first matches soft-float `sqrtf*`. It then handles `fadd_fast`, `fsub_fast`, `fmul_fast`, `fdiv_fast`, and `frem_fast` by reading both operands, rejecting non-finite inputs, executing the normal binary op, rejecting non-finite results, applying random ULP error, and writing the immediate result. `float_to_int_unchecked` uses checked conversion with `Round::TowardZero` and turns an unrepresentable result into UB.

For host unary functions, the intrinsic name is parsed into a float type and operation, then the matching `host_unary_float_op` specialization runs. `pow*` and `powi*` read scalar operands, use fixed C-standard results when available, otherwise call host float operations, apply random error, adjust NaNs, and write the scalar.

## Dependencies

The file depends on rustc apfloat IEEE semantics (`HalfS`, `SingleS`, `DoubleS`), MIR binary operations, rustc type information, and Miri's `math.rs` helpers. It uses interpreter reads/writes, `binary_op`, `float_to_int_checked`, and the machine's NaN/non-determinism behavior through `adjust_nan`.

## Integration Points

`intrinsics/mod.rs` falls through to `emulate_math_intrinsic` when a non-atomic, non-SIMD intrinsic is not otherwise matched. SIMD math emulation in `intrinsics/simd.rs` reuses the same lower-level `math.rs` operations for per-lane behavior. Core `Machine` hooks in `machine.rs` also use `math.rs` to inject float non-determinism into normal interpreter float operations.

## Risks

Host-backed operations are intentionally imprecise and platform-influenced, mitigated by fixed-value rules, clamping, and random error. f128 support is incomplete for host unary and power intrinsics. Fast float intrinsics enforce finite inputs/results as UB, so any mismatch with the compiler's intrinsic contract would be user-visible. Name parsing by suffix must stay aligned with rustc intrinsic naming.

## Test/Build Signals

Tests should cover all supported float widths, fixed-value edge cases such as zeros, infinities and signaling NaNs, non-finite rejection for `f*_fast`, representability checks for `float_to_int_unchecked`, and deterministic behavior when float non-determinism is disabled. Build warnings will catch missing f128 implementations only when those code paths are compiled but not necessarily when executed.
