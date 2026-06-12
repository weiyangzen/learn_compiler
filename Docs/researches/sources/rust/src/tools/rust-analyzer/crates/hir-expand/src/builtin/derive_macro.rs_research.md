# Research: sources/rust/src/tools/rust-analyzer/crates/hir-expand/src/builtin/derive_macro.rs

## Purpose
This file implements builtin derive expansion for traits that rust-analyzer models internally: `Copy`, `Clone`, `Default`, `Debug`, `Hash`, ordering/equality traits, and `CoercePointee`. It parses the annotated ADT from token trees, derives structural information, and emits approximate Rust token trees that support type checking and IDE features.

## Important APIs/Data Structures
- `register_builtin!` declares `BuiltinDeriveExpander`, dispatch functions, and name lookup.
- `BuiltinDeriveExpander::expand` applies def-site hygiene to the invocation span before dispatching.
- `VariantShape` models unit, tuple, and record variant fields and can synthesize patterns and field-name lists.
- `AdtShape` models struct, enum, and union layouts, including enum default variant index.
- `BasicAdtInfo` stores the ADT name, shape, generic/const params, where predicates, and associated type paths found in fields.
- `AdtParam` records generic parameter token trees, optional const types, and declared bounds.
- `parse_adt`, `parse_adt_from_syntax`, and `to_adt_syntax` convert macro input token trees into syntax and then into derive metadata.
- `expand_simple_derive` and `expand_simple_derive_with_parsed` generate the common `impl Trait for Type<...> where ...` shell.
- Per-trait functions such as `clone_expand`, `debug_expand`, `hash_expand`, `partial_eq_expand`, `ord_expand`, and `partial_ord_expand` generate trait bodies.
- `coerce_pointee_expand` uses `SyntaxEditor` to validate and rewrite generics/where clauses for `DispatchFromDyn` and `CoerceUnsized` impls.

## Control Flow
Lookup maps a derive name to an enum variant. Expansion first marks the span with def-site context, then calls the trait-specific function. Most derives call `expand_simple_derive`, which parses the ADT, rejects unions when unsupported, builds trait bounds for generic params and field associated types, and quotes an impl body supplied by the derive-specific closure. The body generators use `VariantShape`/`AdtShape` to build match patterns over structs and enum variants, with special handling for empty enums and unions where supported. `Default` separately detects `#[default]` on enum variants and only constrains generics when the default body needs field defaults. `CoercePointee` has a longer validation and rewrite path: it requires a transparent struct with fields, identifies the pointee type parameter, checks `?Sized`, substitutes a synthetic `__S` type in bounds, adds `Unsize<__S>`, reparses the edited struct, then emits two marker trait impls.

## Dependencies
The file depends heavily on local token-tree quoting, span hygiene, `ExpandDatabase`, `syntax_bridge`, `syntax` AST/editing APIs, `parser::SyntaxKind`, `intern::sym`, `itertools`, `rustc_hash::FxHashSet`, `either`, tracing, and the local `tt` representation. It also relies on `dollar_crate` from `builtin::quote` to produce `$crate`-relative trait paths.

## Integration Points
`builtin.rs` re-exports lookup and expander types. `db.rs` dispatches `MacroDefKind::BuiltInDerive` through this file and parses the resulting token tree into macro expansion files. Attribute handling supplies derive input token trees after cfg and attribute processing. Generated impls feed later HIR/type inference layers as if they came from macro expansion.

## Risks
The file intentionally approximates rustc derive behavior, so subtle mismatches can affect IDE type checking. Generic bound generation is complex, especially for associated types in fields and `Default` enum behavior. `CoercePointee` rewrites syntax trees and does non-short-circuiting substitutions to catch all occurrences; missed type forms or incorrect bound duplication can produce invalid impls. Generated token spans all use synthetic/hygienic spans, so diagnostics and navigation depend on accurate span maps from parse/token conversion.

## Test/Build Signals
There are no local unit tests here. Important validation signals are rust-analyzer macro expansion and type-inference tests for derived traits, empty enums, unions, generic bounds, `#[default]`, and `derive(CoercePointee)`. Build failures would catch quote syntax and AST API drift, while behavioral tests are needed to catch semantic mismatches with rustc.
