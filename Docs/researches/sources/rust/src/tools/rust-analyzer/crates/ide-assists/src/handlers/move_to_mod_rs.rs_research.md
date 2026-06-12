# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/move_to_mod_rs.rs

## Purpose
Implements `move_to_mod_rs`, the inverse of `move_from_mod_rs`: it converts a module file `foo.rs` into directory module layout `foo/mod.rs`.

## Important APIs/data structures
- `move_to_mod_rs(acc, ctx)` is the assist entry point.
- `ast::SourceFile` represents the current file contents.
- HIR module lookup comes from `ctx.sema.file_to_module_def`.
- `trimmed_text_range` enforces selection of all meaningful content.
- `AnchoredPathBuf` carries the relative destination `./<module_name>/mod.rs`.
- `builder.move_file` performs the actual file move.

## Control flow
1. Finds the source file AST and resolves the current VFS file to a HIR module.
2. Compares the trimmed selected range with the trimmed whole-file range.
3. Rejects if the current module is already `mod.rs`.
4. Rejects if the meaningful selection is not the whole file.
5. Uses the module name to build a destination directory path.
6. Registers a refactor assist that moves the current file to `<name>/mod.rs`.

## Dependencies
- Depends on rust-analyzer HIR module layout detection.
- Depends on source selection utility logic and virtual file path anchoring.
- Does not inspect module child files; moving the parent file is the only operation.

## Integration points
- Uses `AssistId::refactor("move_to_mod_rs")`.
- Integrates with file-system-capable source changes through `builder.move_file`.
- Complements `move_from_mod_rs` for round-tripping module layout.

## Risks
- Requires all-file selection to avoid accidental file moves.
- Root files (`main.rs`, `lib.rs`) are not valid conversion targets.
- Existing destination conflicts are left to lower layers or callers.
- Child module references remain untouched; the tests note sibling files are not moved or rewritten.

## Test/build signals
- Tests cover the trivial conversion, partial selection rejection, already-`mod.rs` rejection, root file rejection, and a module containing a child module declaration.
- Coverage markers track `already_mod_rs` and `not_all_selected`.
