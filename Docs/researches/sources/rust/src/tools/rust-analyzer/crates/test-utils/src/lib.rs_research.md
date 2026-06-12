# Research: sources/rust/src/tools/rust-analyzer/crates/test-utils/src/lib.rs

## Purpose
Public facade for rust-analyzer test utilities: rich text comparison, cursor/range marker extraction, tag and annotation parsing, benchmark helpers, fixture parsing, and project-root/path utilities.

## Important APIs/data structures
Re-exports `AssertLinear`, `Fixture`, `FixtureWithProjectMeta`, `MiniCore`, `bench_fixture`, `FxHashMap`, and `dissimilar::diff` as `__diff`. Defines `CURSOR_MARKER`, `ESCAPED_CURSOR_MARKER`, `assert_eq_text!`, `RangeOrOffset`, marker extraction helpers, `add_cursor`, `extract_tags`, and annotation extraction.

## Control flow
`assert_eq_text!` prints a whitespace-specific message or diff before panicking. Marker helpers remove `$0` markers and return offsets/ranges. Tag extraction strips XML-like tags while recording ranges. Annotation extraction maps caret comments to source ranges and supports continuations.

## Dependencies
Depends on standard collections/fs/path/env utilities, `paths`, `profile::StopWatch`, `stdx::is_ci`, `text_size`, and internal modules `assert_linear`, `bench_fixture`, and `fixture`.

## Integration points
Syntax tests use `assert_eq_text`, `extract_range`, `bench`, `bench_fixture`, and `project_root`. Many rust-analyzer tests use fixture and annotation helpers.

## Risks
Marker extraction treats two `$0` markers as a range and one as an offset. Annotation parsing is whitespace-sensitive and can represent overlapping ranges, so small formatting changes affect tests.

## Test/build signals
Local `test_extract_tags` verifies tag extraction; downstream tests broadly exercise the public helpers.
