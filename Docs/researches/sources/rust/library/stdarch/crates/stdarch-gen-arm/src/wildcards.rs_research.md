# Research: sources/rust/library/stdarch/crates/stdarch-gen-arm/src/wildcards.rs

## Purpose

`wildcards.rs` defines the wildcard vocabulary used by ARM generator specs and wildcard strings. It parses placeholders for types, NEON/SVE vector types, sizes, predicates, LLVM links, predication forms, custom substitutions, and scaled type conversions, then formats them back to their spec syntax.

## Important APIs and Data Structures

- `Wildcard` variants cover type placeholders, NEON/SVE derived types, size forms, type-kind forms, predicate inference, maximum predicate inference, scaling, LLVM link substitution, `_n` variants, predicate-form masks, and custom substitutions.
- `is_nonpredicate_type()` identifies type-producing wildcards that are not predicate-specific.
- `get_typeset_index()` extracts the input type-set index from type, NEON type, or SVE type wildcards, defaulting to zero.
- `FromStr` parses wildcard syntax with optional tuple suffixes, input-set indices, modifiers, and `as <type>` scaling.
- `Display` serializes every wildcard variant back to its brace-free wildcard spelling.

## Control Flow

`FromStr` applies a single regular expression to split a wildcard into name, tuple size, index, modifiers, and optional scale target. It maps known names such as `type`, `neon_type`, `sve_type`, `size`, `predicate`, and `llvm_link` to typed variants. NEON type modifiers are parsed as `SuffixKind`; type-kind modifiers are parsed as `TypeKindOptions`; predicate-form wildcards are recognized from underscore-prefixed names whose suffix parses as `PredicationMask` and includes a merging form.

If an `as <type>` clause is present, the parsed wildcard is wrapped in `Wildcard::Scale` with the target parsed as a `TypeKind`. Unknown bare names without tuple, index, or modifiers become `Custom` substitutions.

## Dependencies

The module depends on `crate::fn_suffix::SuffixKind`, `crate::predicate_forms::PredicationMask`, and `crate::typekinds::{ToRepr, TypeKind, TypeKindOptions, VectorTupleSize}`. It uses `regex::Regex` with `LazyLock` for parsing and `serde_with` for string serialization/deserialization.

## Integration Points

`wildstring.rs` embeds these wildcards inside strings and asks `LocalContext` to resolve them. `typekinds.rs` embeds wildcard types inside `TypeKind::Wildcard`. `predicate_forms.rs` uses the `PredicateForms` wildcard to expand predicated intrinsic variants. NEON suffix handling connects to `fn_suffix.rs`, while `Scale` allows wildcard-provided types to be represented as another target type.

## Risks

The parser calls `unwrap()` when converting a NEON suffix modifier after `SuffixKind::from_str()`, so an invalid suffix can panic instead of returning a clean parse error. Predicate-form wildcard parsing rejects masks without merging, so specs must include `m` when using forms such as `_mxz`. The regular expression is permissive for custom names, meaning misspelled known wildcards can become `Custom` if they have no disallowed adornments. `Display` for scaled wildcards uses the target type's Rust representation, which may not preserve the exact input spelling.

## Test and Build Signals

There are no local tests in this file. Signals come from `typekinds.rs` and `wildstring.rs` tests that parse wildcard forms, plus generator runs that resolve all placeholders through context. Useful failures include "invalid wildcard", invalid tuple size/type index/type errors, predicate-form masks without merging, and unresolved custom substitutions during wildcard string building.
