# Research: sources/rust/library/core/src/num/mod.rs

## Purpose

`mod.rs` is the public and internal hub for `core::num`. It wires together numeric submodules, re-exports stable numeric types and errors, defines helper macros used by primitive integer implementations, implements inherent methods for signed and unsigned primitive integers, provides ASCII-related `u8` helpers, defines `FpCategory`, and implements integer parsing from strings and ASCII byte slices.

This file is the place where the shared signed and unsigned macro bodies become actual primitive APIs. It imports `int_macros.rs` and `uint_macros.rs`, supplies per-type macro parameters, and adds methods that are not part of those macro bodies.

## Important APIs and Data Structures

Public re-exports include `IntErrorKind`, `ParseIntError`, `TryFromIntError`, `ParseFloatError` when float formatting/parsing is enabled, `NonZero` and concrete `NonZero*` aliases, `Saturating`, and `Wrapping`. The `niche_types` module is exposed as permanently unstable internals.

Important local macros include:

- `try_opt!`, a const-compatible replacement for early-returning `?` on `Option`.
- `sign_dependent_expr!`, used to generate signed/unsigned-specific docs.
- `u8_xe_bytes_doc!`, `i8_xe_bytes_doc!`, and pointer-width byte-doc macros.
- `midpoint_impl!`, which implements overflow-free midpoint for signed and unsigned integers.
- `widening_mul_impl!`, `widening_carryless_mul_impl!`, and `carrying_carryless_mul_impl!`, which add widening and carry-less multiplication helpers.
- `from_str_int_impl!`, which implements `FromStr`, `from_str_radix`, `from_ascii`, and `from_ascii_radix` for all primitive integers.

Primitive impl blocks instantiate `int_impl!` for signed integers and `uint_impl!` for unsigned integers. `u8` also defines ASCII classification, case conversion, escaping, and UTF-8 boundary helpers. `u16` defines `is_utf16_surrogate`. `usize` defines internal byte-repeat helpers used by low-level numeric/string operations.

`FpCategory` is a stable enum with `Nan`, `Infinite`, `Zero`, `Subnormal`, and `Normal`, used by floating-point classification APIs.

## Control Flow

At module initialization level, the file imports internal dependencies and declares child modules. Public API flow is largely macro expansion: signed and unsigned primitive impl blocks call shared macro bodies with type-specific parameters, then append helper methods such as midpoint, widening multiplication, carry-less multiplication, or ASCII/UTF-specific operations.

`midpoint_impl!` has separate signed and unsigned paths, plus variants that use a wider type when one is available. Unsigned same-width midpoint uses the Hacker's Delight branchless average formula. Signed same-width midpoint uses a related formula plus an adjustment for odd negative sums to preserve rounding toward zero.

Widening multiplication casts operands into a wider type and multiplies exactly. Carry-less multiplication either delegates to a wider type's `carryless_mul` or, for `u128`, manually splits into `u64` halves and uses a Karatsuba-style composition to produce low and high halves.

ASCII `u8` methods are direct predicate or bit-mask operations over byte ranges. Case conversion toggles or sets `ASCII_CASE_MASK` only when the byte is in the relevant alphabetic range. Unsafe ASCII conversion checks the byte with `assert_unsafe_precondition!` before calling `ascii::Char::from_u8_unchecked`.

Integer parsing first validates radix, rejects empty input, handles optional signs, and then processes the remaining digits. `can_not_overflow` allows a fast unchecked loop for conservatively small inputs. Longer inputs use checked multiplication and addition/subtraction, returning `ParseIntError` variants for invalid digits or positive/negative overflow.

## Dependencies

The file depends on internal `core` modules and compiler support: `crate::panic::const_panic`, `crate::str::FromStr`, `crate::ub_checks::assert_unsafe_precondition`, `crate::{ascii, intrinsics, mem}`, and child modules `imp`, `error`, `float_parse`, `nonzero`, `saturating`, `traits`, and `wrapping`.

Macro-expanded primitive APIs depend on `int_macros.rs` and `uint_macros.rs`. Parsing depends on `ParseIntError`, `IntErrorKind`, `char::to_digit`, checked integer arithmetic, and `const_panic!` for invalid radix in const contexts.

Conditional compilation controls float parsing exports with `#[cfg(not(no_fp_fmt_parse))]` and pointer-width-specific implementations with `#[cfg(target_pointer_width = "...")]`.

## Integration Points

This module is the integration layer between primitive language types and the library's public `core::num` namespace. It connects primitive inherent methods with internal algorithms from `imp`, representation wrappers from `nonzero` and `niche_types`, and public wrapper types such as `Wrapping` and `Saturating`.

The integer parsing implementations integrate with `str::parse` and `FromStr`, while `from_ascii` and `from_ascii_radix` expose byte-slice parsing for unstable `int_from_ascii`. The public error types re-exported here are the observable failure contracts for parsing and integer conversion.

The ASCII helpers on `u8` integrate with `core::ascii::Char` and `ascii::EscapeDefault`. `u16::is_utf16_surrogate` integrates with Unicode scalar validation. `usize::repeat_u8` and `repeat_u16` are crate-internal utilities for word-sized repeated-byte masks.

## Risks

Because this file instantiates primitive APIs for all integer types, macro parameter mistakes can create type-wide documentation, behavior, or const-stability errors. Pointer-width implementations for `isize` and `usize` are particularly easy to desynchronize across bit counts, byte examples, and actual backing types.

Parsing logic is risk-sensitive because it must distinguish invalid digits, empty strings, unsupported signs, positive overflow, and negative overflow while remaining const-compatible and efficient. The fast path in `can_not_overflow` is conservative; if it became non-conservative, unchecked arithmetic in the fast loop could overflow.

Carry-less and widening multiplication helpers are unstable and rely on exact bit-level behavior. The special `u128` carry-less implementation manually composes halves, so shift widths and low/high ordering are critical.

ASCII methods are simple but public and stable; changing their ranges would affect compatibility with documented ASCII and WHATWG whitespace definitions. Unsafe ASCII conversion must keep its precondition aligned with `ascii::Char` validity.

## Test and Build Signals

The file contains many rustdoc examples attached to generated primitive APIs, ASCII methods, parsing functions, and `FpCategory`. Stability annotations identify stable public contracts, while `#[unstable]` and `#[rustc_const_unstable]` mark active feature-gated surfaces.

Const build signals are prominent: many methods are `pub const fn`, parsing has a const `FromStr` impl behind `const_convert`, and radix panics use `const_panic!`. Target coverage is signaled by explicit `target_pointer_width` cfg blocks for `isize` and `usize`.

No tests were run for this research item. Relevant validation would include rustdoc tests, primitive integer library tests, const-eval tests for parsing and arithmetic, feature-gated tests for unstable APIs, and cross-target builds for pointer-width-specific blocks.
