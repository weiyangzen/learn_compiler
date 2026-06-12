# Research: sources/rust/library/core/src/num/uint_macros.rs

## Purpose

This file defines the `uint_impl!` macro that expands the inherent API for Rust's primitive unsigned integer types. The macro is parameterized by the exposed self type, the backend primitive used by intrinsics, the same-width signed type, type-width constants, and documentation examples. Its expansion supplies constants, bit inspection/manipulation routines, endian conversion, overflow-mode arithmetic families, division and rounding helpers, logarithms, powers, square root, byte-array conversion, legacy min/max functions, and unstable widening/truncation helpers.

The file is foundational for keeping `u8`, `u16`, `u32`, `u64`, `u128`, and `usize` behavior consistent while still allowing docs and implementation details to vary by width.

## Important APIs/Data Structures

- `uint_impl!`: the only top-level item in this file. It generates inherent methods for one unsigned primitive type per invocation.
- Associated constants: `MIN`, `MAX`, and `BITS`.
- Bit APIs: `count_ones`, `count_zeros`, `leading_zeros`, `trailing_zeros`, `leading_ones`, `trailing_ones`, `bit_width`, `isolate_highest_one`, `isolate_lowest_one`, `highest_one`, `lowest_one`, rotations, funnel shifts, carryless multiplication, `extract_bits`, `deposit_bits`, and `reverse_bits`.
- Cast APIs: `cast_signed` plus unstable `saturating_cast_signed`, `checked_cast_signed`, and `strict_cast_signed`.
- Arithmetic families: `checked_*`, `strict_*`, `unchecked_*`, `saturating_*`, `wrapping_*`, and `overflowing_*` variants for addition, subtraction, multiplication, division, remainder, negation, shifts, and powers.
- Big-integer helper APIs: `carrying_add`, `borrowing_sub`, `carrying_mul`, and `carrying_mul_add`.
- Division and numeric helpers: `checked_div_exact`, `div_exact`, `unchecked_div_exact`, integer logs, `isqrt`, Euclidean division/remainder, `div_floor`, `div_ceil`, `next_multiple_of`, `checked_next_multiple_of`, `is_multiple_of`, and power-of-two helpers.
- Byte conversion APIs: `to_be`, `to_le`, `from_be`, `from_le`, `to_*_bytes`, and `from_*_bytes`.
- Conversion traits used by unstable methods: `traits::TruncateTarget` and `traits::WidenTarget`.

## Control Flow

Most methods are thin, const-friendly wrappers around compiler intrinsics or already-defined primitive operations. The macro uses several repeated control-flow patterns:

- Checked methods return `Option`, guarding overflow, underflow, zero divisors, or out-of-range shifts before calling unchecked intrinsics or composing from overflowing methods.
- Strict methods reuse overflowing or checked variants and call `imp::overflow_panic::*` when the operation is invalid.
- Unchecked methods assert unsafe preconditions through `assert_unsafe_precondition!` before delegating to unchecked intrinsics.
- Saturating methods either use saturating intrinsics directly or convert a checked failure into `Self::MAX` or `0`.
- Wrapping methods use wrapping intrinsics, casts, or normal division/remainder where unsigned arithmetic cannot overflow except for a zero divisor.
- Overflowing methods return `(value, bool)`, usually from `*_with_overflow` intrinsics; unsigned division and remainder always report `false` after normal operation.
- Power methods use exponentiation by squaring, with separate paths when `intrinsics::is_val_statically_known(exp)` can guide optimization.
- Logarithm helpers return `None` for invalid inputs in checked variants and panic in non-checked variants. `checked_ilog` has special compile-time-known base cases for base 2 and 10.
- Endian methods branch through `cfg_select!`; byte conversions use `mem::transmute` for native-endian arrays and compose with endian conversion for portable byte orders.

## Dependencies

The macro depends on core compiler and library internals rather than external crates:

- `intrinsics` for population counts, leading/trailing zero counts, rotation, byte swap, bit reverse, wrapping and unchecked arithmetic, overflow detection, exact division, carryless multiply, and widening multiplication helpers.
- `imp::overflow_panic`, `imp::int_log10`, `imp::int_sqrt`, and `imp::int_bits` for panic paths and specialized numeric algorithms.
- `NonZero` for non-zero-specific `highest_one`, `lowest_one`, and logarithm paths.
- `cfg_select!`, `try_opt!`, `assert_unsafe_precondition!`, `crate::hint::assert_unchecked`, `mem::transmute`, and `size_of`.
- Stability and const-stability attributes such as `#[stable]`, `#[unstable]`, `#[rustc_const_stable]`, and `#[rustc_const_unstable]`.

## Integration Points

This macro is intended to be invoked by the primitive unsigned integer modules that define the standard library surface for `u*` and `usize`. The generated inherent methods are consumed directly by user code, by other core numeric wrappers such as `Wrapping<T>`, and by operator implementations in `core::ops` through primitive arithmetic lowering.

The file also integrates with compiler diagnostics and optimization:

- `#[track_caller]` preserves useful panic locations for strict, unchecked, shift, division, and rounding methods.
- `#[rustc_inherit_overflow_checks]` keeps debug/release overflow behavior aligned with primitive operators for methods such as `pow`, `next_power_of_two`, and `next_multiple_of`.
- Unsafe precondition checks distinguish language UB from library UB for unchecked arithmetic and exact shifts.
- Many methods are `const fn`, so changes affect both runtime code and compile-time evaluation.

## Risks

- Unsafe methods rely on exact precondition matching with their checked counterparts. A mismatch can silently introduce undefined behavior.
- Division and remainder variants still panic on zero for wrapping, strict, saturating, overflowing, Euclidean, and rounding methods where the API intentionally delegates to primitive division.
- Shift APIs have several subtly different semantics: checked shifts reject out-of-range counts, wrapping/overflowing shifts mask counts, unbounded shifts return zero, and exact shifts reject shifted-out non-zero bits.
- `isqrt` contains optimizer assertions based on monotonicity and non-overflow assumptions. Incorrect edits can cause hard-to-diagnose core test failures.
- Endian and byte conversions rely on integer POD layout and `mem::transmute`; their safety comments and array sizes must remain accurate.
- Stabilization placeholders such as `CURRENT_RUSTC_VERSION` and unstable feature gates indicate surface area that may be in transition.
- Optimization-sensitive comments show deliberate formulation choices, for example avoiding a wrapping operation in `checked_add` and `checked_sub` to preserve better code generation.

## Test/Build Signals

- The file contains extensive doctest examples, including `should_panic` cases and feature-gated examples for unstable APIs.
- Build signals are primarily compiler validation of macro expansion, const-evaluation legality, stability attributes, intrinsic calls, and unsafe precondition macros.
- Numeric behavior should be validated across all unsigned widths because macro parameters affect docs, casts, byte sizes, and intrinsic backend types.
- Target-endian coverage matters for `from_be`, `from_le`, `to_be`, `to_le`, and byte-array conversions.
- Debug versus release overflow behavior matters for methods marked with `#[rustc_inherit_overflow_checks]`.
- Core numeric tests should include boundary values: `0`, `1`, `MAX`, powers of two, shift counts equal to and greater than `BITS`, zero divisors, and exact-division or exact-shift failure cases.
