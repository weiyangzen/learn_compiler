# Research: sources/rust-clippy/tests/ui/author/issue_3849.rs

## Purpose
Clippy UI fixture for compile-test diagnostics and suggestion stability; directly names Clippy lints such as `zero_ptr`, `transmute_ptr_to_ref`, `transmuting_null`, `missing_transmute_annotations`, and `author`.

## Important APIs/Data Structures
functions: `main`; crate/item attributes include `allow(dead_code)`, `allow(clippy::zero_ptr)`, `allow(clippy::transmute_ptr_to_ref)`, `allow(clippy::transmuting_null, clippy::missing_transmute_annotations)`, and `clippy::author`.

## Control Flow
`main` is the primary compile-test entry point; it sequences representative expressions rather than implementing runtime behavior.

## Dependencies
depends mainly on the Rust standard library and the compile-test harness.

## Integration Points
compile-test directives are embedded, including `//@ check-pass`; integrates with Clippy UI testing through expected diagnostics, revisions, and stderr normalization.

## Risks
renaming or reclassifying the referenced lint names would require fixture and expected-output updates; small syntax edits may intentionally affect exact diagnostic spans and suggestion applicability.

## Test/Build Signals
the `//@` and `//~` comments are compile-test signals for revisions, auxiliary builds, and diagnostic expectations; crate-level lint attributes configure which Clippy or rustc diagnostics should be active; passing behavior is checked by the regular Clippy UI compile-test harness and expected output files; source size is 396 bytes across 16 lines.
