# Research: sources/rust-clippy/tests/ui/as_conversions.rs

## Purpose
Clippy UI fixture for compile-test diagnostics and suggestion stability; directly names Clippy lints such as `as_conversions`, and `borrow_as_ptr`.

## Important APIs/Data Structures
functions: `main`, and `converting`; macro invocations/definitions: `external!`, and `with_span!`; crate/item attributes include `warn(clippy::as_conversions)`, and `allow(clippy::borrow_as_ptr, unused)`.

## Control Flow
`main` is the primary compile-test entry point; it sequences representative expressions rather than implementing runtime behavior; helper functions provide alternate lint contexts, generic signatures, trait methods, or suppression cases.

## Dependencies
uses `proc_macros::{external, with_span}`; extern crates `proc_macros`.

## Integration Points
compile-test directives are embedded, including `//@aux-build:proc_macros.rs`, `//~^ as_conversions`, and `//~| as_conversions`; integrates with Clippy UI testing through expected diagnostics, revisions, and stderr normalization.

## Risks
renaming or reclassifying the referenced lint names would require fixture and expected-output updates; small syntax edits may intentionally affect exact diagnostic spans and suggestion applicability.

## Test/Build Signals
the `//@` and `//~` comments are compile-test signals for revisions, auxiliary builds, and diagnostic expectations; crate-level lint attributes configure which Clippy or rustc diagnostics should be active; passing behavior is checked by the regular Clippy UI compile-test harness and expected output files; source size is 432 bytes across 25 lines.
