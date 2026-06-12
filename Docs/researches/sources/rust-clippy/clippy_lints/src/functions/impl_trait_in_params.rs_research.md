# Research: sources/rust-clippy/clippy_lints/src/functions/impl_trait_in_params.rs

## Purpose

`impl_trait_in_params.rs` reports public function, inherent method, and selected trait method parameters that use argument-position `impl Trait`.

## Important APIs/Data Structures

The main helper is `report`, which emits `IMPL_TRAIT_IN_PARAMS` and suggests adding a named generic parameter. Public entry points are `check_fn`, `check_impl_item`, and `check_trait_item` called from the `Functions` pass.

## Control Flow

`check_fn` handles public item functions outside tests, `check_impl_item` handles public inherent methods outside tests, and `check_trait_item` handles public trait items only when `avoid_breaking_exported_api` allows it. Each path scans generic parameters and reports those where `GenericParam::is_impl_trait()` is true.

## Dependencies

Dependencies include Clippy test detection, late lint context, HIR function kinds, bodies, generics, trait/impl items, visibility queries, and rustc suggestion spans for generics.

## Integration Points

This module integrates with `functions/mod.rs` and configuration around exported API compatibility. It operates on rustc's desugared generic parameters for argument-position impl trait.

## Risks

Suggestion risk is managed by placeholder generic names and `HasPlaceholders` applicability. It does not rewrite parameter types themselves, so fixes require human completion.

## Test/Build Signals

Tests should cover public/private functions, inherent methods, trait methods with and without API-protection config, tests, existing generics, no existing generics, nested bounds, and suggestion spans.
