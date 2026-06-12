# Research: sources/rust/src/tools/clippy/clippy_lints/src/single_component_path_imports.rs

## Purpose

Implements the style `SINGLE_COMPONENT_PATH_IMPORTS` lint, detecting redundant imports like `use regex;` in Rust 2018 and later.

## Important APIs/Data Structures

`SingleComponentPathImports` buffers findings in `NodeMap<Vec<SingleUse>>` so item-level lint attributes apply correctly. `SingleUse` stores imported name, span, owning item id, and whether a machine-applicable deletion is safe. `ImportUsageVisitor` tracks references that require the import through `self::name` paths in expressions and types.

## Control Flow

`check_crate` skips editions before 2018 and recursively scans modules with `check_mod`. `track_uses` records private single-component use items, nested imports, local macro definitions, and `self::module` reuse. `check_item` later drains buffered findings for that item and emits either an empty-span suggestion or help-only diagnostic.

## Dependencies

Depends on rustc AST item/use-tree shapes, edition detection, node ids, macro definitions, and early lint diagnostics. It uses source-map expansion checks and visibility filtering to avoid public or macro-generated imports.

## Integration Points

Runs as an `EarlyLintPass`, before name resolution can fully reason about all imports, so it relies on AST patterns and self-path tracking. It integrates with module recursion by calling `check_mod` on loaded modules.

## Risks

The main risk is removing an import needed for `self::crate_name` style references or macro reexports. Nested use-tree suggestions are not always machine-applicable, hence help-only diagnostics for those cases.

## Test/Build Signals

Useful tests include direct `use foo;`, nested `use {foo, bar};`, macro reexports, public imports, `self::foo` expressions/types, nested modules, edition 2015 suppression, and rustfix applicability.
