# Research: sources/rust/src/tools/tidy/src/tests_revision_unpaired_stdout_stderr.rs

## Purpose

`tests_revision_unpaired_stdout_stderr.rs` detects mismatches between revisioned Rust tests and their `.stdout`/`.stderr` expectation files.

## Important APIs and Data Structures

The public API is `check(tests_path, tidy_ctx)`. Constants include compare-mode `IGNORES`, output `EXTENSIONS`, and one `SPECIAL_TEST`. The check uses `BTreeSet` for stable file ordering and `BTreeMap` mapping test names to expected revisions.

## Control Flow

The check walks directories under `tests`, skipping ignored directories and `auxiliary`. In each directory it collects shallow `.rs`, `.stdout`, and `.stderr` siblings. It parses unrevisioned `//@ revisions:` headers from Rust tests using `iter_header`, then validates output files: revisioned tests must not have unrevisioned output files, and output filename revision components must be declared revisions unless they are known compare modes or bitwidth stderr cases.

## Dependencies

It depends on `crate::iter_header`, `crate::walk::{walk_dir, filter_dirs}`, filesystem directory reads, and compiletest output naming conventions.

## Integration Points

`main.rs` runs this with `tests_path`. It complements compiletest by catching stale or mistyped expectation filenames before they silently stop matching intended revisions.

## Risks

The parser is directory-local and shallow by design. It assumes test names cannot contain dots and asserts that. New compare modes must be added to `IGNORES` or this check can report valid files as unexpected revisions.

## Test and Build Signals

`x test tidy` reports unrevisioned output files for revisioned tests and output files for unexpected revisions, including both output and source paths.
