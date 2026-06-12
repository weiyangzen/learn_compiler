# Research: sources/rust-clippy/tests/ui/blanket_clippy_restriction_lints.rs

## Purpose
Clippy UI fixture for compile-test diagnostics and suggestion stability; directly names Clippy lints such as `restriction`, and `blanket_clippy_restriction_lints`.

## Important APIs/Data Structures
functions: `main`; crate/item attributes include `warn(clippy::blanket_clippy_restriction_lints)`, `warn(clippy::restriction)`, `deny(clippy::restriction)`, and `forbid(clippy::restriction)`.

## Control Flow
`main` is the primary compile-test entry point; it sequences representative expressions rather than implementing runtime behavior.

## Dependencies
depends mainly on the Rust standard library and the compile-test harness.

## Integration Points
compile-test directives are embedded, including `//@compile-flags: -W clippy::restriction`, `//@error-in-other-file: restriction`, and `//~^ blanket_clippy_restriction_lints`; integrates with Clippy UI testing through expected diagnostics, revisions, and stderr normalization.

## Risks
renaming or reclassifying the referenced lint names would require fixture and expected-output updates; small syntax edits may intentionally affect exact diagnostic spans and suggestion applicability.

## Test/Build Signals
the `//@` and `//~` comments are compile-test signals for revisions, auxiliary builds, and diagnostic expectations; crate-level lint attributes configure which Clippy or rustc diagnostics should be active; passing behavior is checked by the regular Clippy UI compile-test harness and expected output files; source size is 408 bytes across 14 lines.
