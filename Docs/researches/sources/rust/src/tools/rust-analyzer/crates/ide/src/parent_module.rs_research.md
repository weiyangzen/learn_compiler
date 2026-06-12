# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/parent_module.rs

## Purpose

`parent_module.rs` implements navigation from a file or inline module to the module declaration(s) that include it. It also exposes a helper for finding crates that actually contain a file as a module.

## Important APIs/data structures

- `parent_module(db, FilePosition) -> Vec<NavigationTarget>` is the IDE feature entry point.
- `crates_for(db, file_id) -> Vec<Crate>` returns relevant crates whose crate def maps contain modules for the file.
- `Semantics` parses and resolves source files.
- `NavigationTarget::from_module_to_decl` converts HIR modules to declaration navigation targets.
- `crate_def_map(...).modules_for_file(...)` checks real module ownership.

## Control flow

`parent_module` parses the positioned file and looks for an `ast::Module` at the cursor. If the cursor is on a module declaration rather than inside the module's item list, it treats the request as asking for the parent of that module declaration and climbs to the enclosing module. When an AST module is found, it resolves it with `sema.to_def` and returns declaration targets. If no inline module is found, it asks semantics for all module definitions associated with the file and maps those modules to declarations.

`crates_for` starts from `relevant_crates`, filters to crates whose def map has at least one module for the file, sorts the result, and returns it.

## Dependencies

- `hir::{Semantics, crate_def_map}` provides semantic resolution and crate module maps.
- `ide_db::{FileId, FilePosition, RootDatabase}` and base database helpers provide analysis inputs and crate discovery.
- `syntax::algo::find_node_at_offset` and `ast::Module` locate inline module syntax.
- `itertools::Itertools::sorted` produces deterministic crate ordering.

## Integration points

The feature feeds editor "Locate parent module" commands. `crates_for` is also used by `moniker.rs` to determine the current crate for a file, so this small helper influences LSIF/LSP moniker import/export classification.

## Risks

- A file can be included by multiple module declarations, so callers must handle multiple navigation targets.
- Cursor-on-declaration handling intentionally jumps to the grandparent module, which is useful but subtle.
- `crates_for` filters only crates with module ownership for the file; files outside module trees will return an empty vector.
- Multi-crate ordering matters to downstream users that pick one crate from the vector.

## Test/build signals

The in-file tests cover normal out-of-line modules, cursor on an inline module declaration, nested inline modules, files with multiple parent declarations via `#[path]`, and files included by multiple crates. These are the primary regression signals for both navigation output and `crates_for`.
