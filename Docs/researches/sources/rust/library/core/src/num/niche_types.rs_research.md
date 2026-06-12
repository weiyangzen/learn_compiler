# Research: sources/rust/library/core/src/num/niche_types.rs

## Purpose

`niche_types.rs` defines permanently unstable internal numeric wrapper types with restricted valid ranges. These wrappers are used by `core`, `alloc`, and `std` internals as temporary niche/pattern-type building blocks until language-level pattern types are further developed.

The file creates transparent newtypes around `pattern_type!` values so the compiler and library can represent validity invariants such as "nonzero", "not all ones", "valid nanoseconds", "valid code point range", or "usize without the high bit".

## Important APIs and Data Structures

The central macro is `define_valid_range_type!`. For each declaration like `pub struct Name(int is pattern);`, it generates a `#[repr(transparent)]` newtype around `pattern_type!(int is pattern)` and implements:

- `new(val) -> Option<Self>`, which checks the pattern before constructing.
- `unsafe new_unchecked(val) -> Self`, which constructs without checking.
- `as_inner(self) -> int`, which returns the primitive value.
- `StructuralPartialEq`, `Eq`, `PartialEq`, `Ord`, `PartialOrd`, `Hash`, and `Debug`.

Generated range types include `Nanoseconds`, nonzero inner integer wrappers for unsigned and signed primitive sizes, `UsizeNoHighBit`, not-all-ones wrappers for `u32`, `i32`, `u64`, and `i64`, `NonZeroCharInner`, and `CodePointInner`.

`Nanoseconds` defines `ZERO` and a const-unstable `Default` impl. `CodePointInner` also defines `ZERO` and a stable-looking ordinary `Default` impl. `NotAllOnesHelper` maps selected primitive integer types to their not-all-ones wrapper via the `NotAllOnes<T>` type alias.

## Control Flow

Construction flows through either checked or unchecked paths. `new` performs `if let $pat = val`; on match it transmutes the primitive value into the wrapper, and otherwise returns `None`. `new_unchecked` trusts the caller and transmutes immediately. `as_inner` transmutes the wrapper back to the primitive integer or character type.

Trait implementations intentionally avoid field projection. `PartialEq`, ordering, hashing, and debug formatting all convert through `as_inner`, then delegate to the underlying primitive implementation. `StructuralPartialEq` is implemented manually so constants of these types can be matched without relying on a derived `PartialEq` that would project the pattern-typed field.

The `NotAllOnes<T>` alias resolves through trait implementations for `u32`, `i32`, `u64`, and `i64`, giving generic internal code a way to select the correct restricted wrapper for those primitive types.

## Dependencies

The file depends on `crate::pattern_type`, `crate::mem::transmute`, `crate::cmp::Ordering`, `crate::hash::{Hash, Hasher}`, `crate::marker::StructuralPartialEq`, and `crate::fmt`.

The wrappers depend on compiler support for pattern types and on the correctness of `pattern_type!` as a validity-enforcing representation. Safety comments assume that pattern types are always legal values of their base primitive type.

## Integration Points

The module is exposed from `core::num::mod.rs` as `pub mod niche_types` with documentation marking it as completely unstable. The generated inner types are likely consumed by other core numeric, option-layout, time-duration, character, or nonzero internals that benefit from niche-aware representations without exposing these wrappers as stable API.

The nonzero inner wrappers mirror public `NonZero*` concepts but remain internal representation helpers. `Nanoseconds` provides a constrained `u32` suitable for subsecond duration-style fields. `CodePointInner` and `NonZeroCharInner` provide character/code point validity ranges without relying on unrestricted primitives.

## Risks

The major risk is invalid construction. `new_unchecked` causes immediate language UB if the value does not satisfy the declared pattern, so every caller must uphold the exact range invariant. Pattern boundaries such as `0..u32::MAX`, `..-1 | 0..`, and `'\u{1}' ..= '\u{10ffff}'` must remain semantically aligned with their names.

Transmute-based conversions are compact but sensitive to representation guarantees. The code relies on `#[repr(transparent)]` and pattern types being layout-compatible with their base type. Any change in pattern-type semantics could affect these wrappers.

The manual trait implementations intentionally avoid field projection due to compiler restrictions. Replacing them with derives could regress constant matching or violate the referenced compiler limitation.

## Test and Build Signals

The file is gated with `#![unstable(feature = "temporary_niche_types", issue = "none")]`, making all contents internal and feature-unstable. `Nanoseconds` has a const-unstable `Default` impl behind `const_default`, signaling const-trait build coverage.

Useful tests would focus on checked construction boundaries, `new_unchecked` safety documentation, trait behavior through `as_inner`, constant matching, and layout/niche assumptions. No tests were run for this research item.
