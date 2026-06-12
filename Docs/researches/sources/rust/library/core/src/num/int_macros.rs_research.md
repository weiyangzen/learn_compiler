# Research: sources/rust/library/core/src/num/int_macros.rs

## Purpose

`int_macros.rs` defines `macro_rules! int_impl`, the shared implementation body for Rust's signed primitive integer inherent APIs. The macro is invoked from `core::num::mod.rs` for `i8`, `i16`, `i32`, `i64`, `i128`, and target-width-specific `isize`, with per-type literals for docs, byte examples, bounds, and the corresponding unsigned type.

The file is deliberately macro-heavy because the signed integer types expose nearly identical APIs while differing in bit width, underlying arithmetic type, unsigned partner type, and platform-dependent `isize` behavior. Most generated methods are `const fn`, many are stable public APIs, and several unstable methods expose newer integer helper operations.

## Important APIs and Data Structures

The central API surface is the generated inherent implementation for each signed integer type. It includes associated constants `MIN`, `MAX`, and `BITS`; bit-counting and bit-position helpers such as `count_ones`, `leading_zeros`, `trailing_ones`, `highest_one`, and `lowest_one`; byte and endian conversion APIs; arithmetic families; parsing-adjacent conversion helpers; and generic widening/truncation helpers.

Arithmetic APIs are organized by overflow contract:

- `checked_*` methods return `Option`.
- `strict_*` methods panic on overflow regardless of overflow-check settings.
- `unchecked_*` methods are unsafe and rely on explicit precondition checks.
- `saturating_*` methods clamp at signed bounds.
- `wrapping_*` methods use modular behavior.
- `overflowing_*` methods return `(value, overflowed)`.

Mixed signed/unsigned methods, including `checked_add_unsigned`, `saturating_sub_unsigned`, `overflowing_add_unsigned`, and `wrapping_sub_unsigned`, use the macro's `$UnsignedT` parameter. Signed bigint helper methods such as `carrying_add`, `borrowing_sub`, `carrying_mul`, and `carrying_mul_add` are unstable and designed to interoperate with the unsigned helper APIs on lower words.

The file also exposes signed-specific value APIs: `abs`, `checked_abs`, `strict_abs`, `wrapping_abs`, `unsigned_abs`, `abs_diff`, `signum`, `is_positive`, and `is_negative`. Generic conversion helpers at the end delegate through `traits::TruncateTarget` and `traits::WidenTarget`.

## Control Flow

The macro expands into a long inherent impl block. Most simple bit operations delegate to the same operation on `$UnsignedT`, then cast back to `Self`; examples include rotations, bit reversal, byte swapping, and one-bit isolation. Endian conversion uses `cfg_select!` to choose no-op or swapped behavior at compile time.

Checked arithmetic generally calls an `overflowing_*` primitive and converts the overflow flag into `None`. Strict arithmetic follows the same path but calls `imp::overflow_panic::*` helpers on failure. Unsafe unchecked arithmetic first invokes `assert_unsafe_precondition!`, then calls compiler intrinsics such as `intrinsics::unchecked_add`, `unchecked_sub`, `unchecked_mul`, `unchecked_shl`, or `unchecked_shr`.

Division and remainder have signed-specific exceptional control flow for division by zero and `MIN / -1`. Checked variants reject those cases; overflowing variants return wrapped sentinel values and a `true` flag; wrapping variants select the value component; strict variants route to panic helpers.

Power functions use exponentiation by squaring. `pow` and `wrapping_pow` choose a loop shape based on `intrinsics::is_val_statically_known(exp)` to help constant-exponent optimization. `checked_pow`, `strict_pow`, and `overflowing_pow` use the same exponentiation pattern with their respective overflow contract.

Rounding and Euclidean APIs compute quotient/remainder corrections based on signed remainders and operand signs. Logarithm APIs reject nonpositive inputs, then either use `ctlz_nonzero`, delegate to unsigned implementations, or call `imp::int_log10`. Integer square root rejects negatives and delegates to the unsigned `isqrt`, with an optimizer assertion for the signed result range.

## Dependencies

The macro body assumes names imported or available from `core::num::mod.rs`, including `intrinsics`, `mem`, `assert_unsafe_precondition`, `try_opt!`, `traits`, and the internal `imp` module. It also relies on compiler-only attributes such as `#[stable]`, `#[unstable]`, `#[rustc_const_stable]`, `#[rustc_inherit_overflow_checks]`, and diagnostic attributes.

Compiler intrinsics are important dependencies for overflow arithmetic, unchecked arithmetic, saturating arithmetic, exact division, carry multiplication, static-known-value detection, leading-zero operations, and comparison. Unsafe methods depend on `assert_unsafe_precondition!` to keep language or library UB preconditions explicit in checked builds.

Byte conversion uses `mem::transmute` between integers and `[u8; size_of::<Self>()]`, with safety justified by primitive integer layout. Generic conversion APIs depend on internal traits from `core::num::traits`.

## Integration Points

`mod.rs` imports this file with `#[macro_use] mod int_macros;` and invokes `int_impl!` inside each signed primitive `impl`. The macro is paired with helper macros in `mod.rs`, such as `midpoint_impl!` and `widening_mul_impl!`, which add APIs not defined inside `int_impl`.

The generated APIs integrate with unsigned primitive implementations by casting to `$UnsignedT` or directing users toward unsigned helper methods for low-word bigint arithmetic. They integrate with internal numeric algorithms through `imp::int_log10`, `imp::int_sqrt`, and `imp::overflow_panic`.

The generated methods are also part of Rust's stable primitive API surface, so rustdoc examples, stability annotations, const-stability annotations, and panic behavior are part of the integration contract with users, tests, and compiler diagnostics.

## Risks

The largest risk is semantic drift across signed integer types because one macro change affects every signed primitive and every target-width `isize` implementation. Edge cases around `Self::MIN`, `-1`, shift widths, and sign extension are especially sensitive.

Unsafe methods are high risk because an incorrect precondition can either reject valid code or permit immediate undefined behavior. The exact shift and exact division APIs are unstable and encode subtle reversibility requirements, making their preconditions easy to get wrong.

Several methods rely on compiler optimization assumptions: `checked_isqrt` uses `assert_unchecked`, power methods branch on statically known exponents, and arithmetic uses intrinsics expected to lower efficiently. Misstated range facts can cause miscompilation rather than ordinary panics.

Platform-dependent `isize` expansion is another risk. `$ActualT`, `$UnsignedT`, docs, byte arrays, and bit counts must stay aligned for 16-, 32-, and 64-bit targets.

## Test and Build Signals

The file is saturated with doctest examples generated by `#[doc = concat!(...)]`, which signals that rustdoc tests cover many public behaviors for each expanded type. Stability and const-stability attributes indicate these APIs are compiled in both runtime and const contexts.

Internal signals include `#[track_caller]` on panic-producing APIs, `#[inline]` or `#[inline(always)]` on most methods, and `#[rustc_inherit_overflow_checks]` where debug/release overflow behavior intentionally follows the caller. Unsafe methods carry explicit `assert_unsafe_precondition!` checks, which are build-time and runtime instrumentation points for UB-sensitive paths.

No tests were run for this research item. Based on the source, useful validation would include primitive numeric UI tests, const-eval tests, doctests for generated examples, Miri or UB-check coverage for unchecked methods, and cross-target builds for `isize` width-specific expansions.
