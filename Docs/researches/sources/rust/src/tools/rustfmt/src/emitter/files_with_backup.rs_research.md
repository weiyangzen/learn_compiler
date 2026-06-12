# Research: sources/rust/src/tools/rustfmt/src/emitter/files_with_backup.rs

## Purpose

`emitter/files_with_backup.rs` writes formatted files while preserving a `.bk` backup of the previous file.

## Important APIs and Data Structures

- `FilesWithBackupEmitter` is a zero-field emitter implementing `Emitter`.

## Control Flow

For each real file with changed text, the emitter writes formatted content to a sibling path with extension `tmp`, renames the original file to the same path with extension `bk`, then renames the temp file to the original path. Unchanged files are skipped.

## Dependencies

The module depends on the parent emitter API and `std::fs`.

## Integration Points

This emitter is selected when file output is requested with backup creation. Like `FilesEmitter`, it requires `FileName::Real` and therefore is not appropriate for stdin formatting.

## Risks

The backup and temp names are derived with `with_extension`, which replaces the original extension rather than appending to it. Existing `.tmp` or `.bk` files may be overwritten or rename operations may fail. The multi-step rename sequence has partial-failure states: for example, the original may already be moved to backup if the final rename fails.

## Test/Build Signals

There are no local tests. Useful integration signals include changed-file backup creation, no backup for unchanged files, behavior when backup/temp paths already exist, and error propagation from write or rename failures.
