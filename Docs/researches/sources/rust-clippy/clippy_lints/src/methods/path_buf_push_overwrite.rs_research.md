# Research: sources/rust-clippy/clippy_lints/src/methods/path_buf_push_overwrite.rs

## Purpose
Detects `PathBuf::push` calls with absolute path arguments, where the push overwrites the existing path instead of appending to it.

## Important APIs/Data Structures
The entry point is `pub(super) fn check`. It works over the call expression and the argument expression, looking for string literal path arguments that are absolute.

## Control Flow
The check extracts the path argument as a literal-like source value. If the argument represents an absolute path, it emits `PATH_BUF_PUSH_OVERWRITE` with a suggestion to remove the root separator from the pushed path.

## Dependencies
Uses Clippy diagnostics and snippets plus Rust HIR literal inspection. It depends on the parent method lint to have already identified a `push` call on a `PathBuf`-like receiver.

## Integration Points
Emits the parent lint constant `PATH_BUF_PUSH_OVERWRITE`. The module is focused on the argument-specific overwrite behavior rather than receiver classification.

## Risks
Only simple literal path forms are reliably handled. Platform-specific absolute path syntax can make the lint more subtle, especially for Windows prefixes.

## Test/Build Signals
Tests should cover Unix absolute paths, Windows absolute paths if supported by the lint logic, relative paths, non-literal arguments, and generated suggestion text.
