# Research: sources/rust/compiler/rustc_trait_selection/src/error_reporting/infer/note_and_explain.rs

## Purpose

This file adds explanatory notes and suggestions to type mismatch diagnostics. It handles common `TypeError` cases such as distinct closure types, async blocks, opaque `impl Trait`, numeric literal mismatches, generic parameter confusion, associated type projection mismatches, cyclic closure/coroutine types, and `#[target_feature]` function pointer casts.

## Important APIs/data structures

- `TypeErrCtxt::note_and_explain_type_err` is the main public method for adding context to an existing diagnostic.
- `suggest_constraint` searches HIR generic bounds and parent trait/impl items for places to constrain an associated type.
- `expected_projection` coordinates associated type mismatch suggestions.
- `suggest_constraining_opaque_associated_type`, `point_at_methods_that_satisfy_associated_type`, and `point_at_associated_type` provide specialized associated-type guidance.
- `constrain_generic_bound_associated_type_structured_suggestion` and `constrain_associated_type_structured_suggestion` produce structured suggestions for adding `Assoc = Ty` to trait bounds.
- `format_generic_args` prints generic arguments for diagnostic suggestions.

## Control flow

`note_and_explain_type_err` dispatches primarily on `TypeError`. For sort mismatches it further dispatches on expected and found `TyKind`s, adding notes for closure identity, async block identity, distinct opaque types, numeric literal suffixes, generic parameter labels, and associated type guidance. Projection mismatches call `expected_projection`, which first avoids recursive suggestions, then tries callable associated functions, bound constraints, opaque-associated-type constraints, and associated type default labels before falling back to generic help. Other `TypeError` cases add targeted notes for cyclic closure/coroutine types and target-feature casts.

## Dependencies

The file depends on `TypeErrCtxt`, `ObligationCause`, `ObligationCauseCode`, `TypeError`, type printing (`FmtPrinter`), HIR generic bounds, source snippets, associated item queries, and structured diagnostic APIs. It also uses `suggest_constraining_type_param` from `rustc_middle::ty`.

## Integration points

This method is called by broader inference error reporting when a type error already exists and needs additional explanatory context. It shares `TypeErrCtxt` facilities with region and suggestion modules, including type normalization, equality checks, source map snippets, and generic/associated item queries.

## Risks

This file has many heuristic branches. Overeager suggestions can be misleading, so many paths check body ownership, local HIR availability, callable scope, projection kind, impl-comparison context, and recursive type containment. Source snippet failures can suppress structured suggestions. Associated type logic is especially sensitive to trait bound shape, parent generic ownership, and default associated type semantics.

## Test/build signals

Tests should include distinct closures, distinct async blocks, opaque type mismatches, integer-to-float literal suggestions, type parameter mismatches, projection versus concrete type mismatches, associated function alternatives, associated type defaults, and target-feature function pointer casts. Build signals are stable construction of suggestions with valid spans and successful printing of generic arguments.
