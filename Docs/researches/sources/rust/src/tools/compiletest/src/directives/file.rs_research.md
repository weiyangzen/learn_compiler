# Research: sources/rust/src/tools/compiletest/src/directives/file.rs

## Purpose

`file.rs` extracts all compiletest directive lines from one source file and records whether the file explicitly opts out of `std` or `core` support.

## Important APIs and Data Structures

- `FileDirectives<'a>` stores the file `path`, parsed directive `lines`, and `has_explicit_no_std_core_attribute`.
- `FileDirectives::from_file_contents()` is the only constructor and scans source text line by line.

## Control Flow

The constructor trims each line, detects exact `#![no_std]` and `#![no_core]` prefixes, and otherwise calls `line_directive()` to parse `//@` lines into `DirectiveLine` values. Line numbers come from `LineNumber::enumerate()`.

## Dependencies

The module depends on `camino::Utf8Path`, `LineNumber`, and `directives::line::{DirectiveLine, line_directive}`.

## Integration Points

`lib.rs` uses `FileDirectives` during test discovery. `directives.rs` uses it for early validation, early revision extraction, implied directive injection, full property loading, and test description creation.

## Risks

The `no_std`/`no_core` scan is intentionally naive and can misclassify unusual comments or string literals. Only lines beginning with `//@` after whitespace trimming become directives; block comments or doc comments are ignored.

## Test and Build Signals

`directives/tests.rs` exercises parsing indirectly through early checks and the implied `needs-target-std` behavior for codegen tests. Build signals are correct suite collection and no unexpected implied std requirement for no-std/no-core codegen tests.
