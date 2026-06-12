# Research: sources/rust-clippy/tests/ui/author/blocks.rs

## Purpose
Clippy UI fixture for compile-test diagnostics and suggestion stability; directly names Clippy lints such as `no_effect`, and `author`.

## Important APIs/Data Structures
functions: `main`; crate/item attributes include `allow(redundant_semicolons, clippy::no_effect)`, `feature(stmt_expr_attributes)`, `rustfmt::skip`, and `clippy::author`.

## Control Flow
`main` is the primary compile-test entry point; it sequences representative expressions rather than implementing runtime behavior; async blocks/functions are present so the fixture covers lowered future state and await-sensitive lint logic.

## Dependencies
requires nightly features declared at crate level.

## Integration Points
compile-test directives are embedded, including `//@ check-pass`, and `//@edition:2018`; integrates with Clippy UI testing through expected diagnostics, revisions, and stderr normalization.

## Risks
renaming or reclassifying the referenced lint names would require fixture and expected-output updates; nightly feature gates or target-specific directives make the fixture sensitive to compiler and platform support; small syntax edits may intentionally affect exact diagnostic spans and suggestion applicability.

## Test/Build Signals
the `//@` and `//~` comments are compile-test signals for revisions, auxiliary builds, and diagnostic expectations; crate-level lint attributes configure which Clippy or rustc diagnostics should be active; passing behavior is checked by the regular Clippy UI compile-test harness and expected output files; source size is 376 bytes across 24 lines.
