# Research: sources/rust/library/core/src/default.rs

## Purpose

`default.rs` defines Rust's core `Default` trait, the compiler built-in derive macro, and primitive default implementations. It supplies the standard generic way to construct a type's conventional initial value.

## Important APIs and Data Structures

- `Default` is a const trait with the required associated function `default() -> Self`.
- `Default` derive macro is compiler built-in and accepts the enum variant attribute `#[default]`.
- `default_impl!` generates const `Default` impls for primitives.
- Built-in defaults here include `()`, `bool`, `char`, `ascii::Char`, all integer types, and floating-point types.

## Control Flow

Calling `T::default()` or `Default::default()` dispatches to the impl for `T`. Derived struct defaults call `Default::default()` for each field. Derived enum defaults select the unit variant marked `#[default]`. The primitive macro expands to inline const impls that return literals such as `false`, zero, `'\x00'`, `AsciiChar::Null`, or `0.0`.

## Dependencies

The module imports `crate::ascii::Char as AsciiChar`. It integrates with rustc through `#[rustc_diagnostic_item = "Default"]`, `#[rustc_builtin_macro(Default, attributes(default))]`, and the `const_default` gate.

## Integration Points

`Default` is used by struct update syntax, generic initialization APIs, derived impl generation, collections, options/configuration structs, and many standard-library types outside this file. The primitive impls are the base cases for derived defaults over aggregate types.

## Risks

Changing primitive defaults is a massive behavioral break. The enum derive rules must reject invalid `#[default]` placements such as non-unit or non-exhaustive variants. Const trait gating must remain aligned with compiler support. `Default` is not guaranteed to mean zeroed memory for arbitrary types, even though many primitive defaults are zero-like.

## Test/Build Signals

Build signals include derive macro expansion, enum `#[default]` validation, const default feature checks, and primitive impl availability. Doctests cover struct and enum derives plus manual impls. Runtime tests should verify primitive defaults, struct field defaults, enum selected variants, and generic `T: Default` call sites.
