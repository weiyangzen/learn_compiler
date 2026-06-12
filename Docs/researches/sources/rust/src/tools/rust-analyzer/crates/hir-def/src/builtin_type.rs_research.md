# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/builtin_type.rs

## Purpose

This file defines rust-analyzer's representation of Rust builtin scalar and primitive types. Builtin types are always available and are not owned by any crate, so the module provides stable enum values and conversions to names, suffixes, and display strings.

## Important APIs/Data Structures

- `BuiltinInt` covers signed integer types: `isize`, `i8`, `i16`, `i32`, `i64`, and `i128`.
- `BuiltinUint` covers unsigned integer types: `usize`, `u8`, `u16`, `u32`, `u64`, and `u128`.
- `BuiltinFloat` covers `f16`, `f32`, `f64`, and `f128`.
- `BuiltinType` covers `char`, `bool`, `str`, signed ints, unsigned ints, and floats.
- `BuiltinType::all_builtin_types` returns the 19 builtin names and enum values.
- `BuiltinType::by_name` resolves a `Name` to a builtin type.
- `AsName for BuiltinType` converts enum values back to root `Name`s.
- `from_suffix`, `from_suffix_sym`, and `Display` impls provide string and symbol conversions for numeric types.

## Control Flow

The module is straightforward table-driven conversion code. `all_builtin_types` builds a fixed array of `(Name, BuiltinType)` pairs using interned root symbols. `by_name` linearly scans that array. `AsName` and `Display` use exhaustive matches. Numeric `from_suffix` helpers return `None` for unrecognized suffixes and otherwise return the corresponding enum variant.

## Dependencies

The module depends on `hir_expand::name::{AsName, Name}` and interned symbols from `intern::{sym, Symbol}`. It uses only standard formatting beyond those dependencies.

## Integration Points

- Name resolution can inject or recognize builtin types through `BuiltinType::all_builtin_types` and `by_name`.
- Attribute repr parsing in `attrs.rs` uses `BuiltinInt::from_suffix` and `BuiltinUint::from_suffix` to turn `#[repr(i32)]` or `#[repr(usize)]` into ABI integer types.
- Type lowering and display layers can use `AsName` and `Display` for stable user-facing primitive names.

## Risks

- The fixed count in `all_builtin_types` must match the returned array length; adding a builtin type requires updating both the enum and array size.
- `by_name` is linear, which is fine for 19 entries but should stay small.
- `f16` and `f128` are included here, so downstream feature gating must happen elsewhere if language availability differs by edition or compiler feature.
- Suffix parsing accepts only exact lowercase primitive names.

## Test/Build Signals

There are no local tests. Compile-time exhaustiveness catches many enum update mistakes. Functional validation is indirect through name resolution, type lowering, repr parsing, and primitive type display tests elsewhere.
