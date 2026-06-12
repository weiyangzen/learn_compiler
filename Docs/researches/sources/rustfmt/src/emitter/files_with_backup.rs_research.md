# Research: sources/rustfmt/src/emitter/files_with_backup.rs

## Purpose
`files_with_backup.rs` writes formatted output to files while preserving the previous file content as a `.bk` backup.

## Important APIs/data structures
`FilesWithBackupEmitter` is a stateless `Emitter` implementation.

## Control flow
`emit_formatted_file` requires a real path, compares original and formatted text, and does nothing if unchanged. For changes, it writes formatted text to a same-path `.tmp`, renames the original file to `.bk`, then renames the temp file to the original path.

## Dependencies
The file depends on shared emitter types and `std::fs`.

## Integration points
This backend is used when file output is requested with `make_backup` enabled. It shares the same `FormattedFile` contract as other emitters.

## Risks
The temp and backup names are produced with `with_extension("tmp")` and `with_extension("bk")`, which can collide with existing files. The rename sequence is not fully transactional; failure after renaming the original can leave only the backup or temp file. It does not print modified filenames and panics for stdin through `ensure_real_path`.

## Test/build signals
There are no inline tests. Filesystem integration tests should cover backup creation, unchanged no-op behavior, collision handling, and error recovery expectations.
