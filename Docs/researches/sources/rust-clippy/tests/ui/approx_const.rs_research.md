# Research: sources/rust-clippy/tests/ui/approx_const.rs

## Purpose
Clippy UI fixture for compile-test diagnostics and suggestion stability; directly names Clippy lints such as `approx_constant`, and `excessive_precision`.

## Important APIs/Data Structures
functions: `main`; crate/item attributes include `warn(clippy::approx_constant)`, and `allow(clippy::excessive_precision)`.

## Control Flow
`main` is the primary compile-test entry point; it sequences representative expressions rather than implementing runtime behavior.

## Dependencies
depends mainly on the Rust standard library and the compile-test harness.

## Integration Points
compile-test directives are embedded, including `//~^ approx_constant`; integrates with Clippy UI testing through expected diagnostics, revisions, and stderr normalization.

## Risks
renaming or reclassifying the referenced lint names would require fixture and expected-output updates; small syntax edits may intentionally affect exact diagnostic spans and suggestion applicability.

## Test/Build Signals
the `//@` and `//~` comments are compile-test signals for revisions, auxiliary builds, and diagnostic expectations; passing behavior is checked by the regular Clippy UI compile-test harness and expected output files; source size is 2386 bytes across 124 lines.
