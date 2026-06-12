# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/view_item_tree.rs

## Purpose
This debug feature prints the ItemTree for the currently open file. The ItemTree is rust-analyzer's compact representation of top-level items used by later definition and lowering stages.

## Important APIs and Data Structures
`view_item_tree(db, file_id) -> String` is the only API. It creates `Semantics`, finds the first crate for the file, attaches the crate's first edition to the file id, and calls `db.file_item_tree(...).pretty_print(...)`.

## Control Flow
The function returns an empty string if the file is not associated with a crate. Otherwise it resolves the edition-aware file id, retrieves the file item tree from the `DefDatabase`, and formats it with the file edition.

## Dependencies
The module depends on `hir::Semantics`, `hir::db::DefDatabase`, and `ide_db::{FileId, RootDatabase}`. The real data production happens in the HIR definition database.

## Integration Points
The output is consumed by IDE debugging commands, especially for rust-analyzer maintainers investigating item collection. It bridges IDE file ids into HIR's edition-aware item tree query.

## Risks
Files outside crates silently produce empty output, which is simple but gives little diagnostic context. Output stability depends on `pretty_print`, so downstream snapshot-like consumers should expect changes when ItemTree internals change.

## Test/Build Signals
There are no local tests. Build compatibility with `DefDatabase::file_item_tree` and `Semantics::attach_first_edition` is the key signal. Manual validation requires opening a crate file and checking non-empty item tree output.
