# Research: sources/rust/library/stdarch/crates/stdarch-gen-arm/src/matching.rs

## Purpose

`matching.rs` provides generic YAML-deserializable wrappers for selecting one value from several alternatives based on a matched type's size or kind. It lets generator specs express defaults with byte, halfword, doubleword, float, or unsigned overrides and then resolve those alternatives once a `LocalContext` can provide concrete wildcard types.

## Important APIs and Data Structures

- `MatchSizeValues<T>` holds `default`, `byte`, `halfword`, and `doubleword` alternatives.
- `MatchKindValues<T>` holds `default`, `float`, and `unsigned` alternatives.
- `SizeMatchable<T>` is either already `Matched(T)` or `Unmatched { match_size, values }`.
- `KindMatchable<T>` is either already `Matched(T)` or `Unmatched { match_kind, values }`.
- `perform_match(ctx)` resolves unmatched values in place.
- `AsRef`, `AsMut`, and `ToTokens` implementations expose only resolved matched values and intentionally panic if used before matching.

## Control Flow

For size matching, `MatchSizeValues::get()` resolves a wildcard `TypeKind` through `LocalContext` if needed, reads the concrete base type, and selects `byte` for 8-bit, `halfword` for 16-bit, `doubleword` for 64-bit, or `default` otherwise. Unsized base types are rejected because there is no bit width to match.

For kind matching, `MatchKindValues::get()` resolves the wildcard similarly, inspects the base type kind, and selects `float`, `unsigned`, or `default`. `SizeMatchable::perform_match()` and `KindMatchable::perform_match()` replace the enum with `Matched` using either the default when no match type is specified or the selected override when one is specified.

## Dependencies

The module depends on `crate::context::{self, LocalContext}` for error handling and wildcard type resolution, and on `crate::typekinds::{BaseType, BaseTypeKind, TypeKind}` for concrete type inspection. It uses `serde` for spec deserialization/serialization and `quote::ToTokens`/`proc_macro2::TokenStream` so resolved values can participate in code generation.

## Integration Points

These wrappers are intended for generator input structures that need per-type conditional fields while still deserializing cleanly from YAML. Other generator modules can store `SizeMatchable<T>` or `KindMatchable<T>`, call `perform_match()` after establishing a `LocalContext`, and then treat the value as the selected `T` during token emission.

## Risks

`base_type().unwrap()` assumes the matched type is a base, vector, or pointer to a type with a base; custom or unresolved wildcard types can panic. Accessing `as_ref()`, `as_mut()`, or `ToTokens` before `perform_match()` also panics by design. The size matcher only has explicit overrides for 8, 16, and 64 bits, so 32-bit and other sizes fall back to default. The kind matcher only distinguishes float and unsigned; signed integer, boolean, and polynomial kinds fall back to default.

## Test and Build Signals

There are no local unit tests in this file. Build signals are successful serde derivation for generic wrapper uses and successful token generation after matching. Functional signals come from generator specs that use `match_size` or `match_kind`: they should resolve without "cannot match bitsize to unsized type" errors and should not hit the "no match was performed" panics during code emission.
