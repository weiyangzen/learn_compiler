# Research: sources/rust/src/tools/html-checker/main.rs

## Purpose

Checks generated documentation HTML files with `tidy`, muting known rustdoc-specific warnings.

## Important APIs/Data Structures

`check_html_file` builds a `tidy` command and returns the number of stderr lines on failure. `DOCS_TO_CHECK` limits top-level directories. `find_all_html_files` walks and checks files in parallel. macOS has a `check_tidy_version` guard.

## Control Flow

The CLI requires one doc folder, verifies macOS tidy when applicable, walks selected docs with `walkdir`, runs tidy on `.html` files via rayon parallel bridge, prints totals, and exits with an error string if any errors were found.

## Dependencies

Depends on external `tidy`, `walkdir`, `rayon`, `std::process::Command`, and platform cfg for macOS.

## Integration Points

Integrated into Rust doc validation for generated standard library/rustdoc output. Custom rustdoc elements are passed as new block-level tags.

## Risks

Tidy version differences can cause false failures. The muted warning list is policy-sensitive and can mask real markup problems. Parallel command execution can make stderr ordering nondeterministic.

## Test/Build Signals

Signals include file counts, tidy stderr grouped by file, macOS unsupported tidy error, and a final nonzero result when errors are found.
