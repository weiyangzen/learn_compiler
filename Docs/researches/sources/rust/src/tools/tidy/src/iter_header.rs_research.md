# Research: sources/rust/src/tools/tidy/src/iter_header.rs

## Purpose

`iter_header.rs` provides a small iterator helper for compiletest-style header directives beginning with `//@`. Multiple tidy checks reuse it to avoid duplicating directive parsing.

## Important APIs and Data Structures

`HeaderLine<'ln>` records `line_number`, optional `revision`, and directive text. `iter_header(contents, callback)` scans text and invokes the callback for every header line. The `COMMENT` prefix is `//@`.

## Control Flow

For each trimmed line, `iter_header` skips non-header lines. For `//@[rev] directive` forms, it parses the bracketed revision and trims the remainder. For unrevisioned `//@ directive` forms, it passes `revision: None`. A malformed revision directive without `]` panics.

## Dependencies

The module uses only standard string operations. It is `pub(crate)` and depends on compiletest's header syntax convention rather than compiletest code.

## Integration Points

`target_specific_tests.rs`, `tests_revision_unpaired_stdout_stderr.rs`, and `unknown_revision.rs` use this helper to interpret revisions and directives consistently.

## Risks

The parser handles only `//@` comments and intentionally ignores older `// compile-flags`-style annotations. It panics on malformed revision brackets, which turns a malformed header into a tidy crash rather than a diagnostic.

## Test and Build Signals

Integration coverage comes from tidy checks over the test suite. Any syntax drift in compiletest headers should be reflected here and in dependent checks.
