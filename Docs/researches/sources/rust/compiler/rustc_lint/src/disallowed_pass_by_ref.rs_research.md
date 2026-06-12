# Research: sources/rust/compiler/rustc_lint/src/disallowed_pass_by_ref.rs

## Purpose

`disallowed_pass_by_ref.rs` implements an internal rustc tool lint that warns when types annotated `#[rustc_pass_by_value]` are passed as shared references. These types are usually cheap reference-like wrappers, so another reference layer is discouraged.

## Important APIs/Data Structures

The file declares the tool lint `rustc::DISALLOWED_PASS_BY_REF` and the pass `DisallowedPassByRef`. Helpers `path_for_rustc_pass_by_value` and `gen_args` reconstruct a display path for the flagged type, including generic arguments where possible.

## Control Flow

`check_ty` inspects each HIR type. It only handles immutable references and skips associated type contexts detected through `trait_impl_of_assoc`. For the referenced inner type, it calls `path_for_rustc_pass_by_value`. That helper matches resolved paths to definitions marked with `RustcPassByValue`, and also handles `Self` aliases in non-trait impls by resolving the underlying ADT. If a flagged type is found, the pass emits `DisallowedPassByRefDiag` with a span suggestion.

## Dependencies

The implementation depends on HIR type forms, path resolution, `LateContext::qpath_res`, attributes found through `find_attr!`, type-of queries for `Self` aliases, and source-map snippets for rendering generic type and const arguments.

## Integration Points

This is a rustc tool lint, so it integrates with scoped lint handling through the lint store and is intended for compiler-internal style enforcement. It is marked `report_in_external_macro`, making macro-origin diagnostics possible.

## Risks

The reconstruction of generic arguments uses source snippets and falls back to `_`, so suggestions are best-effort. The lint only catches direct type syntax patterns and intentionally ignores mutable references and associated trait implementation contexts.

## Test/Build Signals

Tests should cover direct annotated types, generic annotated types, `Self` aliases in inherent impls, trait-associated contexts that should be skipped, macro-origin cases, and snippet failures for generic arguments.
