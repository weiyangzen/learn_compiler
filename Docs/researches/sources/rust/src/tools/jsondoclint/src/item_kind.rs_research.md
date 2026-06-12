# Research: sources/rust/src/tools/jsondoclint/src/item_kind.rs

## Purpose

Provides a unified `Kind` abstraction over full rustdoc JSON items and path summaries, plus validity predicates for containment contexts.

## Important APIs/Data Structures

`Kind` enumerates item categories including `ProcMacro`, which appears in `ItemEnum` but not `ItemKind`. Methods describe whether a kind can appear in modules, imports, glob imports, traits, or specific roles such as field, impl, variant, trait, and type.

## Control Flow

`from_item` maps `ItemEnum` variants to `Kind`; `from_summary` maps `ItemKind` values from `paths` to the same representation. Validator add-functions use the predicates to reject wrong item references.

## Dependencies

Depends on `rustdoc_json_types::{Item, ItemEnum, ItemKind, ItemSummary}`.

## Integration Points

Used by `validator.rs` to make id-kind checks independent of whether an id resolves through `index` or `paths`.

## Risks

The allowed-context predicates encode rustdoc policy and include FIXME notes. New rustdoc JSON item kinds require updating both mapping functions and predicate logic.

## Test/Build Signals

Signals include validator tests for wrong-kind references and compile errors when `rustdoc-json-types` adds or changes enum variants.
