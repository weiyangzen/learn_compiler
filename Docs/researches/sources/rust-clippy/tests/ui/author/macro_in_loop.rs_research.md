# Research: sources/rust-clippy/tests/ui/author/macro_in_loop.rs

## Purpose
Clippy UI fixture for compile-test diagnostics and suggestion stability; directly names Clippy lints such as `uninlined_format_args`, and `author`.

## Important APIs/Data Structures
functions: `main`; macro invocations/definitions: `println!`; crate/item attributes include `feature(stmt_expr_attributes)`, `allow(clippy::uninlined_format_args)`, and `clippy::author`.

## Control Flow
`main` is the primary compile-test entry point; it sequences representative expressions rather than implementing runtime behavior; branching and loop constructs are intentionally shaped to expose the lint edge cases.

## Dependencies
requires nightly features declared at crate level.

## Integration Points
compile-test directives are embedded, including `//@ check-pass`; integrates with Clippy UI testing through expected diagnostics, revisions, and stderr normalization.

## Risks
renaming or reclassifying the referenced lint names would require fixture and expected-output updates; nightly feature gates or target-specific directives make the fixture sensitive to compiler and platform support; small syntax edits may intentionally affect exact diagnostic spans and suggestion applicability.

## Test/Build Signals
the `//@` and `//~` comments are compile-test signals for revisions, auxiliary builds, and diagnostic expectations; crate-level lint attributes configure which Clippy or rustc diagnostics should be active; passing behavior is checked by the regular Clippy UI compile-test harness and expected output files; source size is 181 bytes across 11 lines.
