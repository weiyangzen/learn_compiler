# Research: sources/rust-clippy/tests/ui/bind_instead_of_map_multipart.rs

## Purpose
Clippy UI fixture for compile-test diagnostics and suggestion stability; directly names Clippy lints such as `bind_instead_of_map`, and `blocks_in_conditions`.

## Important APIs/Data Structures
functions: `main`, `hard_example`, `foo`, and `macro_example`; macro invocations/definitions: `println!`, `macro_rules!`, and `m!`; crate/item attributes include `deny(clippy::bind_instead_of_map)`, and `allow(clippy::blocks_in_conditions)`.

## Control Flow
`main` is the primary compile-test entry point; it sequences representative expressions rather than implementing runtime behavior; helper functions provide alternate lint contexts, generic signatures, trait methods, or suppression cases; macro definitions or expansions create syntax that the lint must inspect after expansion; branching and loop constructs are intentionally shaped to expose the lint edge cases.

## Dependencies
depends mainly on the Rust standard library and the compile-test harness.

## Integration Points
compile-test directives are embedded, including `//~^ bind_instead_of_map`; integrates with Clippy UI testing through expected diagnostics, revisions, and stderr normalization.

## Risks
renaming or reclassifying the referenced lint names would require fixture and expected-output updates; small syntax edits may intentionally affect exact diagnostic spans and suggestion applicability.

## Test/Build Signals
the `//@` and `//~` comments are compile-test signals for revisions, auxiliary builds, and diagnostic expectations; crate-level lint attributes configure which Clippy or rustc diagnostics should be active; passing behavior is checked by the regular Clippy UI compile-test harness and expected output files; source size is 1805 bytes across 66 lines.
