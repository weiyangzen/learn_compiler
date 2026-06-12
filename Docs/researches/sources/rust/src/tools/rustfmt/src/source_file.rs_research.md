# Research: sources/rust/src/tools/rustfmt/src/source_file.rs

## Purpose
This file handles final source-file output, including appending newlines and writing formatted text through an emitter.

## Important APIs/data structures
`append_newline` appends a final newline. `write_file` loads original text, constructs `emitter::FormattedFile`, and delegates output to an `Emitter`. Test-only `write_all_files` emits multiple file records with header/footer.

## Control flow
`write_file` first ensures real file paths when filesystem access is needed. It chooses original text from the filesystem when newline style is explicitly overridden for real files; otherwise it prefers the parse session source map and falls back to the filesystem. It then calls `emit_formatted_file`.

## Dependencies
It depends on `FileName`, `NewlineStyle`, `ParseSess`, emitter traits, filesystem I/O, and test-only config/session helpers.

## Integration points
This is part of rustfmt's output stage after formatting has produced text. It supports emit modes that compare original and formatted source or write changed files.

## Risks
SourceMap stores normalized Unix line endings, so newline-style conflict detection requires reading the original file from disk in some cases. `FileName::Stdin` cannot be emitted to files.

## Test/build signals
Signals include output-mode tests, newline style tests, stdin formatting, filesystem write errors, and emitter behavior for unchanged/changed files.
