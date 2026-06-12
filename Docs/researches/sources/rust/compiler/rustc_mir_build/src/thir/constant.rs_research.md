# Research: sources/rust/compiler/rustc_mir_build/src/thir/constant.rs

## Purpose

This file implements the `lit_to_const` query provider for converting AST literal syntax plus an expected type into a typed `ty::Value` backed by a `ValTree`. It is used by THIR/pattern machinery when literals must be represented as compile-time values.

## Important APIs/Data Structures

- `pub(crate) fn lit_to_const<'tcx>(tcx: TyCtxt<'tcx>, lit_input: LitToConstInput<'tcx>) -> Option<ty::Value<'tcx>>`: converts supported literal forms to `ty::Value`.
- `LitToConstInput`: carries the AST literal, expected type, and whether the literal is syntactically negated.
- `ty::Value { ty, valtree }`: output pairing a type with a constant value tree.
- `ty::ValTree`: compact structural constant representation for strings, bytes, integers, floats, chars, bools, and C string wrapper values.
- `ScalarInt`: integer/float bit representation used for scalar constants.
- Local helper closure `trunc`: normalizes integer widths, truncates `u128` values to the target type width, and builds a `ScalarInt`.

## Control Flow

The function first rejects inputs whose expected type already has an error. It then pattern-matches on `(lit, expected_ty.map(|ty| ty.kind()))`:

- String literals become `&'static str` values with raw bytes in a `ValTree`.
- Byte strings become either the expected `&[u8]`/`&[u8; N]` type, a bare slice/array under `deref_patterns`, or a fresh `[u8; N]` type.
- Byte, bool, char, signed integer, unsigned integer, and typed unsuffixed integer literals become scalar valtrees with the appropriate Rust primitive type.
- C string literals use the `CStr` lang item when available, constructing the newtype around an inner byte-slice value and returning `&'static CStr`.
- Float literals are parsed through `builder::parse_float_into_scalar`, preserving suffix or using the expected float type for unsuffixed floats.
- Error literals, unsupported type/literal combinations, and negated unsigned literals return `None`.

## Dependencies

- `rustc_ast` literal kinds and primitive suffix enums.
- `rustc_abi::Size` for width-aware truncation.
- `rustc_middle::ty` constant, type, valtree, and scalar APIs.
- `TyCtxt` language items and data layout.
- `crate::builder::parse_float_into_scalar` for float parsing.
- `tracing::trace` for debug logging around integer truncation.

## Integration Points

`lib.rs` registers this function as `providers.queries.lit_to_const`. It supports THIR and pattern code that needs literal constants as structural values, including matching, const-pattern handling, and feature-gated deref-pattern byte-string behavior.

## Risks

- Integer truncation must exactly follow the target type width, including pointer-sized integer normalization.
- Negated unsigned literals must not be represented as valid unsigned values in contexts where that would hide an invalid input.
- Byte string typing is context sensitive; mistakes affect pattern typing and deref-pattern behavior.
- C string lowering depends on the `CStr` lang item shape being a newtype around bytes.
- Float parsing failures return `None`, so callers must handle unsupported or invalid float constants.

## Test/Build Signals

- Literal and constant-pattern tests should cover string, byte string, C string, integer suffixes, unsuffixed numeric expectations, floats, chars, bools, and invalid literal/type combinations.
- Feature-gated tests around `deref_patterns` should verify byte strings can produce `[u8]` or `[u8; N]` when expected.
- Build failures would surface through type or API mismatches in `rustc_middle::ty`, language item access, or `parse_float_into_scalar`.
