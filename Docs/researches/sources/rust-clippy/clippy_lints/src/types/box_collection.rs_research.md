# Research: sources/rust-clippy/clippy_lints/src/types/box_collection.rs

## Purpose
Implements `BOX_COLLECTION`, warning on `Box<Collection>` where the collection already heap-allocates.

## Important APIs/Data Structures
`check` detects `Box<T>` and `get_std_collection` identifies known collection types.

## Control Flow
The check confirms the outer type is the `Box` lang item, extracts the first generic type, maps it to supported std collection diagnostic names or `String`, and emits help explaining the extra allocation.

## Dependencies
Uses `qpath_generic_tys`, diagnostic item names, `lang_items().string()`, `MaybeResPath`, and `span_lint_and_help`.

## Integration Points
Invoked from the guarded path-type block in `types/mod.rs`, subject to `avoid_breaking_exported_api`.

## Risks
Only recognized std collections are linted. Custom heap-backed collections are out of scope, and public API changes may be suppressed upstream.

## Test/Build Signals
Test `Box<Vec<_>>`, maps/sets/deques/heaps, `Box<String>`, non-collection boxes, and exported API gating.
