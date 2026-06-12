# Research: sources/rust/src/tools/rustfmt/src/emitter/files.rs

## Purpose

`emitter/files.rs` writes formatted text back to the original source files.

## Important APIs and Data Structures

- `FilesEmitter` stores whether changed file names should be printed.
- `FilesEmitter::new` constructs the emitter.
- The `Emitter` implementation writes changed formatted text to disk.

## Control Flow

For each `FormattedFile`, the emitter first requires a real filesystem path via `ensure_real_path`. If `original_text` differs from `formatted_text`, it overwrites the file with `fs::write`. When configured, it writes the changed file path to the provided output writer. Unchanged files are ignored.

## Dependencies

The file depends on the parent emitter API and `std::fs`.

## Integration Points

This is the normal `EmitMode::Files` sink when backups are not requested. The formatting driver must avoid using it for stdin or custom file names because `ensure_real_path` panics in those cases.

## Risks

Writes are direct overwrites without a temp-file swap, so write failures or interruptions can leave the target file partially updated depending on platform behavior. There is no explicit permission or timestamp preservation logic. `EmitterResult` is always default even when a file changes, so callers that need change detection must use another mechanism.

## Test/Build Signals

There are no local tests in this file. Signals are integration tests for file-writing mode, unchanged-file no-op behavior, printed changed filenames, and error propagation from `fs::write`.
