# Research: sources/rust-bindgen/bindgen/ir/int.rs

## Purpose
`int.rs` defines bindgen's IR enum for integral C/C++ types and small helpers for signedness and known byte sizes.

## Important APIs/data structures
- `IntKind` covers C integer spellings (`SChar`, `UInt`, `LongLong`, etc.), Rust-sized integers (`I8`, `U64`, `I128`), booleans, `wchar_t`, `char16_t`, target-dependent `Char { is_signed }`, and `Custom { name, is_signed }`.
- `IntKind::is_signed` reports whether values should be treated as signed.
- `IntKind::known_size` returns byte sizes for fixed-size and obviously sized kinds.

## Control flow
- Clang builtin type parsing in `context.rs` maps `CXType_*` integer kinds to `IntKind`.
- Enum parsing uses the representation type's `IntKind::is_signed` to decide whether to read signed or unsigned variant values.
- Layout/codegen can use `known_size` when libclang cannot provide layout for some enum cases.

## Dependencies
This file has no project imports and relies only on Rust standard derives and pattern matching.

## Integration points
- `TypeKind::Int` stores `IntKind`.
- Codegen maps `IntKind` to Rust primitive or custom integer tokens.
- `Enum::from_ty` and other numeric analyses depend on signedness.
- `BindgenContext::build_builtin_ty` creates `IntKind` values from Clang types and target options such as distinct `char16_t`.

## Risks
- `WChar` is treated as unsigned because the code lacks target signedness data; this may be inaccurate on some targets.
- C types with target-dependent width (`short`, `int`, `long`) return `None` for `known_size`, so callers need layout data.
- `Custom` uses a static type name without validation here; correctness depends on the producer.

## Test/build signals
- There are no local tests.
- Generated bindings involving enum values, macro integer types, and target-specific `char`/`wchar_t` behavior are the practical validation signals.
