# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/move_from_mod_rs.rs

## Purpose
Implements `move_from_mod_rs`, a file-system assist that converts a module laid out as `foo/mod.rs` into the sibling file layout `foo.rs`. The source text is not changed; the file is moved.

## Important APIs/data structures
- `move_from_mod_rs(acc, ctx)` is the assist entry point.
- `ast::SourceFile` represents the whole current file.
- `ctx.sema.file_to_module_def(ctx.vfs_file_id())` maps the file to a HIR module.
- `trimmed_text_range` compares meaningful selected text with meaningful file text, ignoring surrounding trivia.
- `AnchoredPathBuf` describes the destination path relative to the current VFS file id.
- `builder.move_file` performs the file move source change.

## Control flow
1. Finds the current `SourceFile` and resolves it to a module.
2. Computes trimmed ranges for the user selection and the whole file.
3. Requires the current module to be a `mod.rs` module.
4. Requires the selection to cover all meaningful file contents.
5. Builds a destination path of `../<module_name>.rs`.
6. Registers a refactor assist that moves the current file to that destination.

## Dependencies
- Depends on module resolution and virtual file ids from rust-analyzer HIR/base-db.
- Depends on utility range trimming to support all-file selection while allowing leading/trailing whitespace.
- Uses no syntax rewriting except whole-file source file detection.

## Integration points
- Exposed as `AssistId::refactor("move_from_mod_rs")`.
- Integrates with the source change layer through `builder.move_file`, which is one of the assist builder's file-system operations.
- Complements `move_to_mod_rs.rs`, which performs the inverse conversion.

## Risks
- The assist is intentionally gated on whole-file selection to avoid accidental moves.
- It depends on `module.name`; anonymous root modules like `main.rs` and `lib.rs` naturally fail because no movable module name is available or the module is not `mod.rs`.
- It assumes the target path does not need further conflict handling in this handler.

## Test/build signals
- Tests cover the trivial move, partial selection rejection, non-`mod.rs` rejection, and root `main.rs`/`lib.rs` rejection.
- Coverage markers record `not_mod_rs` and `not_all_selected` paths.
