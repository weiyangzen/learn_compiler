# Research: sources/rust/src/tools/tidy/src/error_codes.rs

## Purpose

This tidy check enforces Rust compiler error-code policy: every defined code must have documentation, appropriate doctest examples unless exempt, UI test coverage unless exempt, and actual compiler usage unless marked no longer emitted.

## Important APIs and Data Structures

Important constants are paths for error code definitions, docs, and tests, plus `IGNORE_DOCTEST_CHECK` and `IGNORE_UI_TEST_CHECK`. Important functions include `check`, `extract_error_codes`, `check_error_codes_docs`, `check_explanation_has_doctest`, `check_error_codes_tests`, and `check_error_codes_used`.

## Control Flow

`check` first verifies no explanation file was removed relative to the base commit, extracts codes from `rustc_error_codes/src/lib.rs`, validates markdown docs and doctest headers, checks UI stderr files for matching codes, then scans compiler Rust sources for `Edddd` occurrences outside line comments.

## Dependencies

Dependencies are `regex`, filesystem reads, tidy diagnostics, walk helpers, base-commit git diff support, and the compiler/error-code directory layout.

## Integration Points

It integrates with compiler diagnostics maintenance and documentation. It coordinates source definitions, markdown explanations, UI test outputs, and compiler code references.

## Risks

Risks include regex/string scanning limitations, verbose warnings not failing for some missing tests, stale exemption lists, and dependence on a discovered base commit for removal checks. Comment filtering only ignores lines starting with `//` after trim.

## Test and Build Signals

Signals are tidy diagnostics for undefined, undocumented, untested, removed, or unused error codes. Unit-level signals are limited; full repository tidy is the meaningful check.
