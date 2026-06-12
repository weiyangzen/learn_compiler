# Research: sources/rust/src/tools/clippy/clippy_lints/src/missing_trait_methods.rs

## Purpose
Implements `MISSING_TRAIT_METHODS`, a restriction lint warning when a trait impl relies on default-provided trait methods instead of explicitly implementing them.

## Important APIs/Data Structures
`MissingTraitMethods` is a late item pass. It uses `DefIdSet` to record trait items implemented in the current impl and iterates `tcx.provided_trait_methods(trait_id)` to find defaults not overridden.

## Control Flow
`check_item` first ensures the lint is active on the impl and the span is local. It filters to trait impls, collects implemented associated trait item IDs, then emits one diagnostic for each provided method missing from the impl, with local or external-trait help text.

## Dependencies
Uses Clippy lint allowance checks, macro locality checks, source snippets, rustc associated item APIs, HIR impl items, and diagnostics.

## Integration Points
Registered with `declare_lint_pass!(MissingTraitMethods => [MISSING_TRAIT_METHODS])`. Intended to be enabled on specific impls rather than globally.

## Risks
The lint is noisy if enabled widely. It only concerns provided methods and does not require associated const/type defaults. Snippet help for external traits depends on source availability.

## Test/Build Signals
Tests should cover impls with all methods, missing default methods, required-only traits, local and external traits, lint allowed/denied on impls, macro-generated impls, and multiple provided methods.
