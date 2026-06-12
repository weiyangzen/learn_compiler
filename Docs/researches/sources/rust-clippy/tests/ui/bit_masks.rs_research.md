# Research: sources/rust-clippy/tests/ui/bit_masks.rs

## Purpose
Clippy UI fixture for compile-test diagnostics and suggestion stability; directly names Clippy lints such as `bad_bit_mask`, `ineffective_bit_mask`, `identity_op`, `no_effect`, and `unnecessary_operation`.

## Important APIs/Data Structures
functions: `main`, `ineffective`, `unsigned`, `signed`, `bitand`, `eq`, and `check`; structs: `Wrapper`; crate/item attributes include `warn(clippy::bad_bit_mask)`, `allow(`, `warn(clippy::ineffective_bit_mask)`, and `allow(clippy::bad_bit_mask, clippy::no_effect, clippy::unnecessary_operation)`.

## Control Flow
`main` is the primary compile-test entry point; it sequences representative expressions rather than implementing runtime behavior; helper functions provide alternate lint contexts, generic signatures, trait methods, or suppression cases; branching and loop constructs are intentionally shaped to expose the lint edge cases.

## Dependencies
depends mainly on the Rust standard library and the compile-test harness.

## Integration Points
compile-test directives are embedded, including `//~^ bad_bit_mask`, `//~| erasing_op`, and `//~^ ineffective_bit_mask`; integrates with Clippy UI testing through expected diagnostics, revisions, and stderr normalization.

## Risks
renaming or reclassifying the referenced lint names would require fixture and expected-output updates; small syntax edits may intentionally affect exact diagnostic spans and suggestion applicability.

## Test/Build Signals
the `//@` and `//~` comments are compile-test signals for revisions, auxiliary builds, and diagnostic expectations; passing behavior is checked by the regular Clippy UI compile-test harness and expected output files; source size is 2624 bytes across 123 lines.
