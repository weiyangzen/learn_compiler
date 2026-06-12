# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/unmerge_imports.rs

## Purpose
This handler extracts one entry from a grouped import into a separate `use` item. For example, it turns `use std::fmt::{Debug, Display};` with the cursor on `Display` into `use std::fmt::{Debug};` plus `use std::fmt::Display;`.

## Important APIs/Data Structures
The entry point is `unmerge_imports(acc, ctx)`. The helper `resolve_full_path` reconstructs the full import path for the selected use tree. It uses `ast::UseTree`, `ast::UseTreeList`, `ast::Use`, `HasAttrs`, `HasVisibility`, `SyntaxFactory`, `SyntaxEditor`, `Removable`, `Position`, and `IndentLevel`.

## Control Flow
The assist creates a source-file editor and finds a `UseTree` at the cursor. It requires the parent `UseTreeList` to contain at least two trees; single imports and single-tree groups are rejected. It finds the enclosing `use` item and resolves the selected tree's full path by walking ancestor use trees up to the `USE` node and concatenating paths. The edit constructs a new `use` item preserving attributes and visibility, removes the selected tree from the original list, and inserts a newline plus indented new `use` after the original item.

## Dependencies
The handler depends on syntax tree removal/editing APIs and AST construction for use items. It does not resolve imports semantically; path reconstruction is purely syntactic.

## Integration Points
The assist registers as `unmerge_imports`. It complements `split_import` by moving one nested use tree into a standalone import while retaining attributes and visibility from the original `use`.

## Risks
Path reconstruction for nested imports, `self`, glob imports, aliases, and visibility is the main risk. Removing the selected tree must leave a syntactically valid grouped import with commas and braces adjusted by `Removable`. Attribute preservation on both old and new imports is intentional but can duplicate attributes semantically.

## Test/Build Signals
Tests cover skipping single imports and single globs, basic unmerge, glob and renamed imports, indented imports, nested imports at different levels, visibility, `self`, and attributes.
