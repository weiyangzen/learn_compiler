# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/per_ns.rs

## Purpose

This file defines `PerNs`, the core container for Rust's separate type, value, and macro namespaces. It lets name resolution represent one textual name that may simultaneously resolve to different definitions in different namespaces.

## Important APIs and data structures

- `Namespace` enumerates `Types`, `Values`, and `Macros`.
- `NsAvailability` is a bitflag summary of which namespaces are present.
- `Item<Def, Import>` stores a definition, its resolved `Visibility`, and optional import provenance.
- `TypesItem`, `ValuesItem`, and `MacrosItem` specialize `Item` for module definitions or macro IDs.
- `PerNs` holds optional `types`, `values`, and `macros` items.
- Constructors include `none`, `values`, `types`, `both`, and `macros`.
- Accessors include `take_types`, `take_types_full`, `take_values`, `take_values_import`, `take_macros`, and `take_macros_import`.
- Transformation helpers include `filter_visibility`, `with_visibility`, `or`, `or_else`, and `iter_items`.

## Control flow

`PerNs` is mostly pure data manipulation. Resolution code constructs namespace entries, merges candidates with `or`, lazily adds lower-priority sources with `or_else`, filters entries by visibility, and then extracts the namespace needed by the caller. `both` is used for definitions such as structs or tuple/unit enum variants that occupy both type and value namespaces.

## Dependencies

It depends on `bitflags`, `ModuleDefId`, `MacroId`, item-scope import provenance types, `ItemInNs`, and `Visibility`. It is used heavily by name resolution, import collection, resolver APIs, scope dumps, and completion-oriented name enumeration.

## Integration points

`PerNs` is the common currency between `DefMap`, `Resolver`, import scopes, glob imports, builtin scope, prelude resolution, and macro lookup. Its import provenance fields allow later code to distinguish direct definitions from imports, extern crates, and globs.

## Risks

The merge semantics are first-wins per namespace. Changing `or` or `or_else` can alter shadowing and prelude precedence across the resolver. Import provenance differs between type/macro items and value items, so conversions in `both` and `iter_items` must preserve the correct import kind. Visibility filtering must apply independently per namespace to avoid leaking a private item through an otherwise public name.

## Test/build signals

Most nameres snapshot tests exercise this file indirectly. Strong signals include tests for same-name type/value/function/module definitions, enum variant imports, glob merges, underscore imports, proc macro subnamespaces, and `type_value_macro_live_in_different_scopes`.
