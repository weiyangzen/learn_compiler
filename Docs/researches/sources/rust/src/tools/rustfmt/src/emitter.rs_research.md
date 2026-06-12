# Research: sources/rust/src/tools/rustfmt/src/emitter.rs

## Purpose

`emitter.rs` defines the common output abstraction for rustfmt's emit modes and re-exports concrete emitter implementations.

## Important APIs and Data Structures

- `FormattedFile` carries a file name plus original and formatted text for one formatting result.
- `EmitterResult` reports whether an emitter observed a diff.
- `Emitter` defines `emit_formatted_file` and optional `emit_header`/`emit_footer` hooks.
- `ensure_real_path` converts a `FileName` into a filesystem path for emitters that write files.

## Control Flow

The formatting driver creates an emitter for the configured emit mode, optionally calls `emit_header`, then feeds each `FormattedFile` through `emit_formatted_file`, and finally calls `emit_footer`. Most emitters ignore header/footer, while aggregate formats such as checkstyle and JSON use them for document framing.

## Dependencies

This module depends on `crate::FileName`, `std::io::Write`, and `std::path::Path`. It declares and re-exports `checkstyle`, `diff`, `files`, `files_with_backup`, `json`, `modified_lines`, and `stdout`.

## Integration Points

The rustfmt session/output layer selects among the re-exported emitter structs based on `EmitMode` and config flags. File-writing emitters call `ensure_real_path`, so stdin formatting must use stdout/diff-like modes instead of file writes.

## Risks

`ensure_real_path` panics for non-real filenames, so callers must route stdin/custom inputs away from file-writing emitters. `EmitterResult::has_diff` is emitter-specific: file/stdout/checkstyle currently return default false even when text changed, while diff/json/modified-lines report changes for control flow such as check mode.

## Test/Build Signals

This file has no direct tests, but every emitter implementation's tests validate the trait contract. Build signals include all emitters compiling against the shared `FormattedFile` and `Emitter` API.
