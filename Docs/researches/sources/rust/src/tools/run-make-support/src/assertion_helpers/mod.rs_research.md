# Research: sources/rust/src/tools/run-make-support/src/assertion_helpers/mod.rs

## Purpose
This module implements text, regex, count, and directory-content assertions for run-make tests.

## Important APIs/Data Structures
Public APIs include `assert_equals`, `assert_contains`, `assert_not_contains`, `assert_contains_regex`, `assert_not_contains_regex`, `assert_count_is`, and `assert_dirs_are_equal`. `SearchDetails` formats failure diagnostics for haystack/needle assertions.

## Control Flow
Each assertion converts inputs to strings, performs a direct or regex check, dumps diagnostic sections on failure, then panics. Directory comparison recursively walks the first directory and compares file bytes against same-named entries in the second.

## Dependencies
It depends on `crate::regex`, `crate::fs`, std panic/path APIs, and its sibling `tests` module under `cfg(test)`.

## Integration Points
`CompletedProcess` methods in `command.rs` delegate stdout/stderr checks here. `lib.rs` re-exports these helpers for direct use in tests.

## Risks
`assert_count_is` currently uses literal `matches` despite wording mentioning regex. `assert_dirs_are_equal` is noted as not robust against symlinks and lacks comprehensive sanity coverage.

## Test/Build Signals
`assertion_helpers/tests.rs` covers basic passing and panicking behavior for text, regex, and count assertions.
