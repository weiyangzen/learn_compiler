# Research: sources/rust/library/stdarch/crates/stdarch-gen-arm/src/fn_suffix.rs

## Purpose

`fn_suffix.rs` bridges older NEON-style intrinsic suffix naming into the generator. It maps vector type metadata and a `SuffixKind` selector to the suffix fragments used in generated function names, including q/non-q forms, lane forms, rotation forms, duplicate forms, tuple sizes, unsigned aliases, and base-size fragments.

## Important APIs/Data Structures

- `SuffixKind` enumerates supported suffix strategies: normal, base, no-q, `_n`, duplicate, lane, rotation, unsigned, tuple, no-x, base byte size, and lane variants without tuple suffixes.
- `type_to_size()` maps known scalar and NEON type spellings to bit widths.
- `make_neon_suffix()` is the primary formatter. It accepts a `TypeKind` and `SuffixKind` and returns the concrete suffix string.
- `FromStr for SuffixKind` maps YAML/config strings such as `noq`, `N`, `lane`, `rot90_laneq`, `u`, and `base_byte_size` to enum variants.
- `Display for SuffixKind` produces diagnostic-friendly names.

## Control Flow

`Signature::build()` detects names with NEON type wildcards that include a suffix selector and delegates suffix construction through wildstring/type machinery. `make_neon_suffix()` requires a vector type, extracts lane count, tuple size, base bit width, base kind prefix character, and whether the vector is 128 bits wide, then formats the requested suffix variant.

`type_to_size()` is also used by constraint building in `intrinsic.rs` when a constraint's maximum range endpoint is a type spelling rather than a numeric literal.

## Dependencies

This file depends on `TypeKind`, `VectorType`, `BaseType`, and `BaseTypeKind`, plus `serde` for spec deserialization and `FromStr` for compact suffix strings.

## Integration Points

`intrinsic.rs` imports `SuffixKind` for `Signature::suffix_type` and `type_to_size()` for immediate range parsing. Wildstring expansion for NEON intrinsic signatures uses this file to keep older NEON naming behavior isolated from the rest of the generator.

## Risks

The type-size mapping is a hard-coded list and panics on unknown type strings. `make_neon_suffix()` also panics for non-vector `TypeKind` values or unhandled vector base types. The file comments note that this is compatibility bridge logic, so it is intentionally self-contained but can become stale if the generator adds new vector or suffix forms.

## Test/Build Signals

Signals include successful generation of NEON suffix names across q and non-q vectors, tuple vectors, lane forms, rotations, and unsigned suffix aliases. Constraint parsing that uses type strings should continue to resolve bit widths. There are no local unit tests in this file; coverage is indirect through generator specs that use NEON suffix wildcards or type-name range bounds.
