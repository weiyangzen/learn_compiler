# Research: sources/rust/src/tools/rust-analyzer/crates/parser/src/grammar/paths.rs

## Purpose
This file parses Rust paths in use, visibility, attribute, type, and expression contexts. It handles absolute paths, qualified paths, path segments, generic/path function arguments, return-type syntax, and mode-specific path argument behavior.

## Important APIs and data structures
- `PATH_FIRST`, `is_path_start`, and `is_use_path_start` identify path starts.
- `use_path`, `vis_path`, `attr_path`, `type_path`, and `expr_path` parse mode-specific paths.
- `type_path_for_qualifier` continues a path from an existing qualifier marker.
- `Mode` controls use/attr/type/expr/visibility differences.
- `opt_path_type_args` parses `<...>`, `(...)`, and `(..)` path argument forms.

## Control flow
`path` parses the first segment and then calls `path_for_qualifier` to consume `::segment` chains. Use mode stops before `::*` and `::{...}` so use-tree parsing can handle those tails. `path_segment` handles leading qualified paths like `<T as Trait>::Assoc`, absolute `::`, normal name refs, and mode-specific recovery. Type path args parse optional `::`, generic arg lists, return type syntax `(..)`, or parenthesized Fn-trait args with optional return type.

## Dependencies
The module depends on expression recovery sets, item recovery sets, type recovery/type parsing, generic args, generic params indirectly through bounds, and shared name/return-type helpers.

## Integration points
Paths are used by nearly every grammar area: items, use trees, visibility, attributes, expressions, types, generic args, and macro fragment parsing. `generic_args.rs` also continues paths from already-completed segments using `type_path_for_qualifier`.

## Risks
Path parsing is one of the main ambiguity centers in Rust. Qualified paths beginning with `<` must coordinate with impl generic parsing. Expression versus type mode changes whether turbofish is accepted. Use paths deliberately stop before group/glob tails. Recovery sets differ by mode, so an overly broad or narrow set can swallow surrounding syntax.

## Test/build signals
Inline tests cover qualified paths, crate paths, empty segments, type path args, generic args, return type syntax, and Fn trait args. Broad parser fixture coverage for items, expressions, types, and use trees is required to validate this module.
