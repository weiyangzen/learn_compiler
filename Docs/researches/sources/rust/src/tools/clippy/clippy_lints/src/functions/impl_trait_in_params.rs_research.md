# Research: sources/rust/src/tools/clippy/clippy_lints/src/functions/impl_trait_in_params.rs

## Purpose
Provides helpers for `IMPL_TRAIT_IN_PARAMS`, warning on public APIs that use `impl Trait` in parameter position and suggesting explicit generic parameters.

## Important APIs/Data Structures
`report` emits the diagnostic and generic-parameter placeholder suggestion. Public helper functions cover free functions, inherent impl items, and trait items.

## Control Flow
`check_fn` handles public item functions outside tests. `check_impl_item` handles public inherent methods only, excluding trait impl methods. `check_trait_item` handles public trait methods when `avoid_breaking_exported_api` does not suppress it. Each path scans generics for `param.is_impl_trait()` and calls `report`.

## Dependencies
Uses rustc HIR function/impl/trait item structures, visibility lookups, test-context detection, generic span helpers, and diagnostics.

## Integration Points
Called from the parent `functions` lint pass. It relies on parent configuration for exported API behavior in trait items.

## Risks
Suggestions contain placeholders because choosing a stable generic name is context-dependent. The lint intentionally targets public APIs where argument-position `impl Trait` can hide generic names from users.

## Test/Build Signals
Tests should cover public/private free functions, inherent methods, trait methods, trait impl exclusions, tests suppression, multiple impl Trait params, existing generics, and suggestion span placement.
