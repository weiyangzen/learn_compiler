# Research: sources/rustfmt/src/emitter/files.rs

## Purpose
`files.rs` writes formatted text back to the original source file without creating backups.

## Important APIs/data structures
`FilesEmitter` stores `print_misformatted_file_names`. `FilesEmitter::new` configures that flag. Its `Emitter` implementation writes changed files and optionally reports their paths.

## Control flow
`emit_formatted_file` calls `ensure_real_path`, compares original and formatted text byte-for-byte, and writes formatted text with `fs::write` only when they differ. If reporting is enabled, it writes the path to the supplied output writer after a successful write.

## Dependencies
The file depends on shared emitter types and `std::fs`.

## Integration points
This is the normal file output backend for `EmitMode::Files` when backup mode is disabled. It is controlled by config flags such as `print_misformatted_file_names`.

## Risks
The write is direct and not atomic; interruption or disk errors can leave a partially written file depending on platform behavior. `ensure_real_path` panics for stdin. File permissions, symlinks, and line-ending changes are handled only by `fs::write` semantics.

## Test/build signals
There are no inline tests in this file. Integration tests should cover file mutation, no-op unchanged writes, path reporting, and stdin rejection at a higher layer.
