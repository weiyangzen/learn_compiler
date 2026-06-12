# Research: sources/rust-clippy/clippy_lints/src/derivable_impls.rs

## Purpose
This file implements `DERIVABLE_IMPLS`, which detects manual `Default` implementations that are equivalent to a derived `Default` implementation and suggests deriving instead.

## Important APIs and Data Structures
- `DerivableImpls { msrv }` stores MSRV for enum default support.
- `check_struct` validates struct default bodies made entirely of default-equivalent field expressions.
- `extract_enum_variant` identifies fieldless enum variants returned by `default`.
- `check_enum` suggests `#[derive(Default)]` plus `#[default]` on the selected variant.
- Helpers include `is_path_self`, `contains_trait_object`, and `determine_derive_macro`.

## Control Flow
`check_item` matches non-expanded, non-derived impls of the `Default` diagnostic trait with exactly one method and no doc/impl-item attributes. It obtains the body expression and ADT type. For structs, `check_struct` rejects generic argument shapes that derive may overconstrain, rejects default expressions with trait-object unsizing adjustments, and accepts tuple, call, or struct expressions whose fields are all default-equivalent. For enums, if MSRV supports `#[default]`, `check_enum` finds a fieldless non-exhaustive-safe variant. The suggestions remove the manual impl and insert derive attributes, and for enums also insert `#[default]`.

## Dependencies
The file uses Clippy configuration, MSRV, default-equivalence checks, block peeling, indentation helpers, diagnostics, and type utilities. Rustc dependencies include HIR impls, bodies, expressions, generic args, ADT definitions, variants, type adjustments, and diagnostic symbols.

## Integration Points
This standalone late pass emits `DERIVABLE_IMPLS`. It overlaps with `default.rs` only conceptually; this file operates on trait impl items rather than expression-level default calls.

## Risks
Derived bounds for generic types can be stricter than manual impl bounds, so the file intentionally skips many generic cases. Trait-object unsizing, const derive feature availability, non-exhaustive variants, unsafe fields indirectly through defaults, and attributes/docs on impls can all make an automatic rewrite inappropriate.

## Test and Build Signals
Tests should cover structs, tuple structs, enum default variants, generic parameters, lifetime-only generics, const default impls with and without `derive_const`, trait object coercions, non-exhaustive variants, doc comments, attributes, and MSRV boundaries. Build signals include rustc derive feature flags, HIR impl shape, and adjustment APIs.
