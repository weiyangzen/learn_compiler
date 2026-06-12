# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/lang_item.rs

## Purpose
`lang_item.rs` collects Rust language items, notable traits, and a set of core traits/macros that rust-analyzer treats specially. It maps `#[lang = "..."]` attributes and known core paths to typed HIR definition IDs so later type inference, lowering, trait solving, builtin derive expansion, and diagnostics can find compiler-known items.

## Important APIs and Data Structures
`LangItemTarget` is a typed target enum for definitions that can be language items: enums, functions, impls, statics, structs, unions, type aliases, traits, and enum variants.

`crate_lang_items` scans one crate. `lang_items` starts from a crate and merges recursively through the extern prelude. `crate_notable_traits` collects traits marked with the notable-trait doc attribute.

The `language_item_table!` macro generates the `LangItems` struct, `LangItemEnum`, assignment by symbol, merge logic, and core fallback resolution for non-lang traits/macros. The table lists many compiler concepts such as `Sized`, `Copy`, `Drop`, operator traits, futures, `Option`, `Result`, ranges, formatting, panic machinery, and builtin derive macros.

Manual resolution in `resolve_manually` derives related associated items from collected traits, such as `Iterator::Item`, `FnOnce::call_once`, operator methods, `PartialEq` methods, and `Deref::deref`.

## Control Flow
`crate_lang_items` first checks the crate's `lang_items` feature flag. If enabled, it walks every module in the crate def map, collects language items from inherent impls and their associated items, then declarations and relevant associated trait items or enum variants. For the core crate, it also resolves selected non-lang traits and macros by walking known module paths in the def map.

After direct collection, `resolve_manually` fills derived associated-item fields by inspecting trait containers and trait item maps. `lang_items` then merges dependency results using the externally visible prelude, preferring items found in the starting crate over dependencies.

## Dependencies
This file depends on item and module IDs from `lib.rs`, `AttrFlags`, `DefDatabase`, `DefMap`, `crate_def_map`, `crate_local_def_map`, `TraitItems`, `Name`, interned symbols, and base-db crate origins. It uses `ItemScope::declarations`, `inherent_impls`, `type_`, and `makro` for scanning and path resolution.

## Integration Points
Type inference and lowering query `lang_items` to find compiler-defined traits, associated types, methods, enum variants, panic functions, formatting structs, and builtin derive support. Builtin derive expansion relies on the non-lang core macro fields such as `CloneDerive`, `DebugDerive`, and `CoercePointeeDerive`. Documentation and completion features can use `crate_notable_traits`.

## Risks
The generated table is large and easy to desynchronize with rustc or rust-analyzer consumers. `LangItems::is_empty` only checks direct lang-item fields, not non-lang or manually resolved fields, so crate query caching behavior depends on direct collection. Core fallback resolution assumes module paths and crate identity match the current core def map. Dependency traversal uses extern prelude deliberately; changing it could reintroduce sysroot/no_std/shadowing cycles.

## Test/Build Signals
Signals are mostly indirect: type inference, trait, builtin derive, format, async, and panic tests depend on correct lang-item lookup. Builtin derive macro tests validate non-lang core derive macro lookup. Changes to the table or manual resolution should run the full `hir-def` and type-inference-adjacent test suites.
