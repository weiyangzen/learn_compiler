# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/child_modules.rs

## Purpose
This module implements the "locate child modules" IDE feature, returning navigation targets for child modules of the module under the cursor or the current source file.

## Important APIs/Data Structures
- `child_modules(db, position)` returns a `Vec<NavigationTarget>` because a module may be included from multiple places.
- It uses `find_node_at_offset::<ast::Module>` to choose the local module context when the cursor is inside or on a module.

## Control Flow
The function parses the file, tries to find an `ast::Module` at the cursor, resolves it to a HIR module, and returns all `module.children(db)` mapped to declaration navigation targets. Without a module node at the cursor, it resolves all module definitions for the file and returns their children.

## Dependencies
Dependencies are limited to `hir::Semantics`, `ide_db::{FilePosition, RootDatabase}`, syntax AST lookup, and `NavigationTarget::from_module_to_decl`.

## Integration Points
The module backs the IDE action documented for VS Code as "rust-analyzer: Locate child modules". Tests consume it through `analysis.child_modules`.

## Risks
Inline modules, out-of-line module declarations, and files included from multiple module declarations can produce surprising multiple targets. Cursor positioning matters because `find_node_at_offset` changes whether results are scoped to a nested module or to the whole file.

## Test/Build Signals
Local tests verify root-file child modules, child modules when invoked on a module declaration, inline modules, and multiple children. Focused signal: `cargo test -p ide child_modules`.
