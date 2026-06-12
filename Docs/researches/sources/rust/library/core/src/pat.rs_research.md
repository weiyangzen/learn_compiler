# Research: sources/rust/library/core/src/pat.rs

## Purpose

This file supports experimental pattern types in `core`. It exports the compiler built-in `pattern_type!` macro, defines the `RangePattern` const trait used for lowering pattern type ranges, implements that trait for integer types and `char`, and adds pointer-related trait impls for non-null pattern types.

The feature is unstable under `pattern_type_macro` and `pattern_type_range_trait`.

## Important APIs/Data Structures

- `#[macro_export] macro_rules! pattern_type` is marked `#[rustc_builtin_macro(pattern_type)]`; its body is a compiler built-in placeholder.
- `pub const trait RangePattern` defines `const MIN`, `const MAX`, and `fn sub_one(self) -> Self`.
- `impl_range_pat!` implements `RangePattern` for signed and unsigned integer primitives.
- A manual `RangePattern` impl for `char` uses `char::MIN`, `char::MAX`, and `char::from_u32`.
- Pattern-type pointer impls provide `CoerceUnsized`, `DispatchFromDyn`, `Unpin`, and unsafe `Freeze` for `pattern_type!(*const T is !null)` and related forms.

## Control Flow

The built-in macro has no local expansion logic; the compiler handles its arguments. `RangePattern::sub_one` for integer types calls `checked_sub(1)` and either returns the decremented value or panics when an exclusive range end is the minimum value.

The `char` implementation subtracts one from the codepoint and tries `char::from_u32`; failure panics with a message specific to exclusive ranges at the start of valid chars.

Pointer trait impls are compile-time trait wiring, not runtime flow. They let non-null pattern pointer types participate in unsizing, dynamic dispatch coercion, pinning, and freeze analysis similarly to their underlying pointer types.

## Dependencies

The file depends on `crate::marker::{Freeze, PointeeSized, Unsize}` and `crate::ops::{CoerceUnsized, DispatchFromDyn}`. It also depends on primitive integer `MIN`/`MAX`, `checked_sub`, `char::from_u32`, and core panic machinery through `panic!`.

Compiler dependencies are substantial: the macro is built-in, `RangePattern` items have lang attributes `RangeMin`, `RangeMax`, and `RangeSub`, and diagnostics use `diagnostic::on_unimplemented`.

## Integration Points

The compiler uses `pattern_type!` and `RangePattern` during pattern type parsing/lowering, especially for range patterns. The lang items expose primitive range bounds and exclusive-end adjustment generically to compiler-generated code.

The pointer pattern type impls integrate with Rust's coercion traits and marker traits so that non-null pointer pattern types preserve expected behavior under unsizing and dyn dispatch.

## Risks

This area is experimental and compiler-driven. The source-level macro body does not describe real expansion semantics, so any analysis or tooling must account for rustc built-in behavior.

`sub_one` panic behavior is part of validating exclusive ranges. Off-by-one mistakes around integer minima or invalid `char` scalar values would produce incorrect range bounds or late panics.

The pointer impls use pattern-type syntax inside trait impl heads. Changes to pattern type syntax, pointer metadata rules, or marker trait behavior could require synchronized compiler and library updates.

## Test/Build Signals

Signals should come from feature-gated compiler tests for `pattern_type!`, range pattern lowering, invalid exclusive lower-bound ranges, and pointer pattern type coercions. The local doc example is `ignore` because core cannot yet test this macro internally.

Build-critical attributes include `#[rustc_builtin_macro]`, the `RangeMin`/`RangeMax`/`RangeSub` lang items, and the unstable feature gates. A broken contract will likely appear as compiler lowering or trait-resolution failures.
