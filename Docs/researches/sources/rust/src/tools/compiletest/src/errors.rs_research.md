# Research: sources/rust/src/tools/compiletest/src/errors.rs

## Purpose

`errors.rs` parses expected UI diagnostic annotations from test source files and defines the normalized diagnostic model used when comparing expected and actual compiler output.

## Important APIs and Data Structures

- `ErrorKind` represents `HELP`, `ERROR`, `NOTE`, `SUGGESTION`, `WARN`, `RAW`, and `UNKNOWN`.
- `Error` stores optional line/column, kind, message, and whether an actual diagnostic requires a source annotation.
- `load_errors()` reads a test file and returns all expected annotations for an optional revision.
- `parse_expected()` parses `//~`, `//~^`, `//~v`, `//~|`, `//~?`, and revision-filtered `//[rev]~` forms.

## Control Flow

`load_errors()` streams the source file, ignoring invalid UTF-8 lines, and tracks the last non-follow annotation. `parse_expected()` matches the annotation sigil, filters by revision, extracts an optional diagnostic kind and message, computes the target line based on adjustment syntax, records the annotation column, and returns the expected `Error`.

## Dependencies

The file depends on filesystem I/O, `BufReader`, `regex`, `OnceLock`, `camino::Utf8Path`, and tracing debug output.

## Integration Points

UI runtest code consumes `load_errors()` when comparing compiler diagnostics. `json.rs` produces actual `Error` values from compiler JSON diagnostics using the same `ErrorKind`.

## Risks

`//~|` panics without a preceding non-follow annotation. Revision-specific annotations panic if used in non-revision tests. Unknown diagnostic kinds are preserved as `ErrorKind::Unknown` for better downstream diagnostics. Line adjustment with many `^` markers can underflow if placed near the top of a file.

## Test and Build Signals

`errors/tests.rs` validates revision filters including hyphenated revision names. UI test suite comparisons are the main integration signal for all annotation forms.
