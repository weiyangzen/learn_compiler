# Research: sources/rust/src/tools/tidy/src/unknown_revision.rs

## Purpose

`unknown_revision.rs` verifies that revision names used in compiletest headers and error annotations were declared by `//@ revisions:` or explicitly allowed by `unused-revision-names:`.

## Important APIs and Data Structures

The public API is `check(tests_path, tidy_ctx)`. Internal helpers are `visit_test_file` and `for_each_error_annotation_revision`. `ErrorAnnRev` records a line number and revision from `//[rev]~` annotations. Sets/maps track declared revisions, unused revision names, and first mention line numbers.

## Control Flow

The check walks Rust tests while skipping filtered directories, non-Rust files, and `auxiliary` directories. For each file, it parses `//@` headers using `iter_header`, collecting declarations and revisioned directive mentions. If `unused-revision-names: *` appears, it skips checking. Otherwise it scans error annotations with a regex, reports revisions present in both declared and unused sets, then reports mentioned revisions absent from both allowed sets in first-use order.

## Dependencies

It depends on `regex`, `OnceLock`, `ignore::DirEntry`, `crate::iter_header`, `crate::walk`, and tidy diagnostics.

## Integration Points

`main.rs` runs this against the tests tree after other test checks. It complements compiletest by making revision naming mistakes fail tidy before test behavior becomes ambiguous.

## Risks

Auxiliary incremental files are skipped because the checker cannot associate them with main test declarations. The error-annotation regex is simplified and only extracts revision names for this check, so syntax changes in compiletest expected-error annotations require updates here.

## Test and Build Signals

`x test tidy` reports unknown revisions with the file and first line number, plus conflicts where a revision name appears in both declaration and unused lists.
