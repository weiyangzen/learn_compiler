# Research: sources/rust-clippy/tests/ui/as_ptr_cast_mut.rs

## Purpose
Clippy UI fixture for compile-test diagnostics and suggestion stability; directly names Clippy lints such as `as_ptr_cast_mut`, `wrong_self_convention`, and `unnecessary_cast`.

## Important APIs/Data Structures
functions: `as_ptr`, and `main`; structs: `MutPtrWrapper`, and `Covariant`; macro invocations/definitions: `addr_of_mut!`; crate/item attributes include `allow(unused)`, `warn(clippy::as_ptr_cast_mut)`, and `allow(clippy::wrong_self_convention, clippy::unnecessary_cast)`.

## Control Flow
`main` is the primary compile-test entry point; it sequences representative expressions rather than implementing runtime behavior; helper functions provide alternate lint contexts, generic signatures, trait methods, or suppression cases.

## Dependencies
depends mainly on the Rust standard library and the compile-test harness.

## Integration Points
compile-test directives are embedded, including `//~^ as_ptr_cast_mut`; integrates with Clippy UI testing through expected diagnostics, revisions, and stderr normalization.

## Risks
renaming or reclassifying the referenced lint names would require fixture and expected-output updates; small syntax edits may intentionally affect exact diagnostic spans and suggestion applicability.

## Test/Build Signals
the `//@` and `//~` comments are compile-test signals for revisions, auxiliary builds, and diagnostic expectations; crate-level lint attributes configure which Clippy or rustc diagnostics should be active; passing behavior is checked by the regular Clippy UI compile-test harness and expected output files; source size is 998 bytes across 38 lines.
