# Research: sources/rust/src/librustdoc/formats/mod.rs

## Purpose

This module wires together rustdoc output format support and defines metadata for implementation blocks. It exposes the common renderer trait/run function and gives HTML/cache code a normalized `Impl` wrapper.

## Important APIs and Data Structures

- `pub(crate) mod cache`, `item_type`, and `renderer` organize output-format support.
- `pub(crate) use renderer::{FormatRenderer, run_format}` exposes the renderer abstraction to callers.
- `Impl { impl_item: clean::Item }` wraps a cleaned impl item for cache and rendering use.
- `Impl::inner_impl` returns the contained `clean::Impl` and panics if the item is not actually an impl.
- `Impl::trait_did`, `def_id`, `is_on_local_type`, and `is_negative_trait_impl` extract trait identity, cache identity, locality, and polarity.

## Control Flow

The wrapper methods mostly delegate into the inner `clean::Impl`. `is_on_local_type` performs a layered locality check: it first asks whether the implemented type is in current cached paths, then treats same-crate trait/type pairs as local, then applies a standard-library exception for `std`, `core`, and `alloc`.

## Dependencies

The file depends on `crate::clean`, `clean::ItemId`, `crate::html::render::Context`, and `rustc_hir::def_id::DefId`. `is_on_local_type` uses `Context` to access `Cache` paths and `TyCtxt` crate names.

## Integration Points

- `Cache::impls` uses `Impl::def_id` as a key to suppress duplicated implementations.
- HTML rendering uses `is_on_local_type` to decide how impl blocks are presented.
- The JSON backend consumes cached impl data through the shared cache populated by format-independent passes.

## Risks

`inner_impl` and `def_id` assume valid wrapper construction and will panic on malformed items or primitive item IDs. The locality heuristic intentionally treats some standard-library impls as local; changes here affect visible grouping of impls rather than type checking. Blanket and auto impl keying must remain stable to avoid duplicate impl rendering.

## Test and Build Signals

Rustdoc rendering tests for impl grouping and duplicate blanket impls are the strongest signals. Compile-time checking catches `ItemId` variant changes. JSON and HTML output comparisons can reveal accidental changes in impl locality.
