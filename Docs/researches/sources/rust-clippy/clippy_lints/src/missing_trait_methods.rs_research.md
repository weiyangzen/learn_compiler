# Research: sources/rust-clippy/clippy_lints/src/missing_trait_methods.rs

## Purpose
Implements `MISSING_TRAIT_METHODS`, a restriction lint that reports default-provided trait methods not explicitly implemented by a trait implementation. It supports policies where wrappers must delegate every trait method rather than inheriting defaults.

## Important APIs/Data Structures
`MissingTraitMethods` is the pass. It builds a `DefIdSet` of trait items implemented by the current impl and compares it against `provided_trait_methods(trait_id)`.

## Control Flow
`check_item` first checks that the lint is active for the impl item and that the span is local. For trait impls, it resolves the trait ID, collects implemented associated items, then iterates provided trait methods missing from the impl and emits diagnostics on the impl span. Local missing methods receive span help at their definition; external traits get textual help based on the trait path snippet.

## Dependencies
The lint depends on HIR impl items, trait associated item metadata, `is_lint_allowed`, macro locality via `span_is_local`, snippets, and diagnostic emission.

## Integration Points
It is registered with `declare_lint_pass!(MissingTraitMethods => [MISSING_TRAIT_METHODS])`. The docs recommend enabling it on specific impls rather than globally, and the code honors lint-level activation through `is_lint_allowed`.

## Risks
The lint may be very noisy if enabled broadly. It only concerns provided methods, not required methods already enforced by the compiler. Snippet extraction for external traits is best-effort.

## Test/Build Signals
Tests should cover local and external traits with provided methods, complete impls, missing default methods, per-impl lint attributes, macro-generated impls, and traits with associated consts/types.
