# Research: sources/rustfmt/src/emitter.rs

## Purpose
`emitter.rs` defines the shared interface and common data model for rustfmt output backends, then re-exports concrete emitters.

## Important APIs/data structures
`FormattedFile` carries a filename, original text, and formatted text for one file. `EmitterResult` currently records whether an emitter detected a diff. `Emitter` requires `emit_formatted_file` and provides default no-op `emit_header` and `emit_footer` hooks. `ensure_real_path` converts `FileName::Real` to `&Path` and panics for stdin or other non-real inputs.

## Control flow
Callers create an emitter based on emit mode, optionally call `emit_header`, call `emit_formatted_file` for each formatted file, then call `emit_footer`. Concrete modules decide whether to write to disk, stdout, JSON, XML, diff output, or modified-line output.

## Dependencies
The file depends on `crate::FileName`, std `io::Write`, and std `Path`. It declares and re-exports the checkstyle, diff, files, backup files, JSON, modified-lines, and stdout emitters.

## Integration points
The rustfmt driver can operate generically over the `Emitter` trait. File-writing emitters use `ensure_real_path`, so stdin must be routed to emitters that can handle non-real names.

## Risks
`ensure_real_path` panics rather than returning an error, so the caller must ensure file emit modes are not used for stdin. `EmitterResult` is minimal and not every emitter sets `has_diff`, so callers must know which emitters provide meaningful diff information.

## Test/build signals
There are no inline tests in this root file. Concrete emitter modules test their own behavior.
