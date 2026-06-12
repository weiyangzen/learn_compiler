# Research: sources/rust-clippy/clippy_lints/src/methods/case_sensitive_file_extension_comparisons.rs

## Purpose
Warns on case-sensitive string suffix checks that look like file extension comparisons, such as `.ends_with(".PDF")`, and suggests path-based case-insensitive extension checks.

## Important APIs/Data Structures
The entry point is `check`, receiving the method expression, call span, receiver, argument, and MSRV. It inspects string literal arguments, receiver type, and whether the receiver has already been case-normalized.

## Control Flow
The check skips receivers already transformed by lower/upper-case methods. It verifies the called method is implemented on `str`, the argument is a short extension literal beginning with `.`, the extension is alphabetic and uniformly cased, and the receiver is `str` or `String`. It then suggests `std::path::Path::new(...).extension().is_some_and(...)` or `map_or(false, ...)` depending on MSRV.

## Dependencies
Uses `clippy_utils` diagnostics, source text, indentation, reindentation, MSRV constants, and method/type resolution. Rustc HIR literal and type APIs identify string extension patterns.

## Integration Points
Called by the methods lint dispatcher under `CASE_SENSITIVE_FILE_EXTENSION_COMPARISONS` for suffix-style comparisons.

## Risks
The suggestion changes from plain string suffix semantics to path extension semantics, so applicability is `MaybeIncorrect`. It may not be appropriate for non-path strings.

## Test/Build Signals
Tests should cover lower/upper extension literals, numeric-only exclusions, already-normalized receivers, `String` and `&str`, MSRV branches, non-extension suffixes, and multiline receivers.
