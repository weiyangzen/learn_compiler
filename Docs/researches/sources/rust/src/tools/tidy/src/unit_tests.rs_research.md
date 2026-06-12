# Research: sources/rust/src/tools/tidy/src/unit_tests.rs

## Purpose

`unit_tests.rs` prevents direct `#[test]` and `#[bench]` usage in places where tests should be outlined into dedicated test files/packages, especially within the standard library.

## Important APIs and Data Structures

The public API is `check(root_path, stdlib, tidy_ctx)`. A local `skip` closure encodes path exemptions for directories, non-Rust files, separate test packages, `tests.rs`/`benches.rs`, and specific standard-library exceptions.

## Control Flow

The check walks the provided root with the skip predicate. For each remaining Rust file, it derives the package from the first relative path component, scans trimmed lines, and reports the first non-comment line containing `#[test]` or `#[bench]` unless the attribute appears only in inline documentation text. The error message differs for standard-library and non-stdlib contexts.

## Dependencies

It depends on `crate::walk::{filter_dirs, walk}`, tidy diagnostics, and path layout conventions for `src`, `compiler`, and `library`.

## Integration Points

`main.rs` runs this three times: `src` and `compiler` with `stdlib = false`, and `library` with `stdlib = true`. It enforces repository test organization policy across compiler and library code.

## Risks

The scanner is textual and may miss multiline attributes or produce false positives in unusual strings. The exception list for alloc internals and std-related directories must be kept current as tests move.

## Test and Build Signals

`x test tidy` reports the file and line containing direct `#[test]` or `#[bench]`, plus guidance on the expected test location.
