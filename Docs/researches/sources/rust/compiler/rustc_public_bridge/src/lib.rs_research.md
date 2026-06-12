# Research: sources/rust/compiler/rustc_public_bridge/src/lib.rs

## Purpose

`lib.rs` defines the core bridge crate API: stable identity tables, bridge associated types, indexed handle behavior, and crate definition filtering.

## Important APIs and Data Structures

- Modules: `alloc`, `bridge`, private `builder`, and `context`.
- `Cacheable` is a trait alias for copyable/debuggable/indexed stable handles.
- `Tables<'tcx, B>` stores `IndexMap`s for defs, alloc IDs, spans, types, instances, type constants, MIR constants, and layouts.
- `Bridge` declares all stable wrapper associated types and their constructor/error/allocation trait bounds.
- `IndexedVal` converts between stable handle values and numeric indices.
- `IndexMap<K, V>` assigns stable indexed values to rustc keys and supports reverse indexing by stable value.
- `filter_def_ids` iterates local or external crate definitions and applies a filter.

## Control Flow

`Tables` methods intern rustc keys or wrap `DefId`s into specific stable definition types through `B` constructors. `IndexMap::create_or_fetch` returns an existing stable index or assigns the next index. Reverse indexing checks that the stored value matches the requested handle. `filter_def_ids` chooses local-def iteration for `LOCAL_CRATE` and index-based external `DefId` construction otherwise.

## Dependencies

The file depends on bridge traits, `CompilerCtxt`, `rustc_data_structures::FxIndexMap`, `rustc_middle` MIR/type types, `rustc_span` IDs/spans, and standard `Debug`, `Hash`, and `Index`.

## Integration Points

All conversion layers share `Tables` to maintain stable identity and enable reverse conversion. Concrete `Bridge` implementations in `rustc_public` supply the stable wrapper types used by this generic crate.

## Risks

Reverse indexing panics if a stale or wrong stable index is provided. Stable IDs are table-local, so they are meaningful only within the conversion/session context that created them. Adding a new stable wrapper requires updating the `Bridge` trait and table helpers consistently.

## Test and Build Signals

Signals include repeated interning returning the same handle, reverse indexing recovering original rustc keys, def wrapper construction for each bridge type, local/external `filter_def_ids` behavior, and compile checks for concrete `Bridge` implementations.
