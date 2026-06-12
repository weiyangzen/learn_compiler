# Research: sources/rust-clippy/clippy_lints/src/single_component_path_imports.rs

## Purpose
Implements the `SINGLE_COMPONENT_PATH_IMPORTS` style lint. It detects redundant imports like `use regex;` in Rust 2018+ where external crates can already be referenced directly by path.

## Important APIs/Data Structures
`SingleComponentPathImports` is an `EarlyLintPass` with a `NodeMap<Vec<SingleUse>>` buffer so diagnostics are emitted while visiting the owning item. `SingleUse` records the imported symbol, span, item id, and whether an automatic suggestion is safe. `ImportUsageVisitor` scans expressions and types for `self::crate_name` references.

## Control Flow
`check_crate` skips pre-2018 editions and recursively scans module item lists via `check_mod`. `track_uses` collects private single-component `use` items, avoids macro reexports, detects nested `use {foo}` cases, and records `self::foo` reuse. `check_item` drains buffered findings for the current item and emits either a machine-applicable deletion for standalone imports or a help-only lint for nested imports.

## Dependencies
The lint uses rustc AST item/use-tree structures, `NodeMap`, early lint source-map expansion checks, edition information, and Clippy diagnostic helpers.

## Integration Points
It is edition-aware and intentionally AST-based so it can reason about import syntax before name resolution. The buffering through item ids helps `#[allow]` attributes on the import item work as expected.

## Risks
Nested import suggestions are not machine-applicable because removing one nested tree element can require syntax rewriting. The lint must avoid imports referenced through `self::name`, or removal can break paths that rely on the import being in module scope.

## Test/Build Signals
No inline tests are present. Expected UI coverage includes standalone imports, nested imports, `self::` reuse in use trees and expression/type paths, public imports, macro reexports, macro expansions, and pre-2018 edition behavior.
