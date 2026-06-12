# Research: sources/rust-clippy/tests/ui-toml/enum_variant_size/enum_variant_size.rs

## Purpose
UI-TOML fixture that exercises Clippy behavior under the local `clippy.toml` configuration for this test directory; its path and item names target the `enum_variant_size` scenario.

## Important APIs/Data Structures
functions: `main`; enums: `Fine`, and `Bad`.

## Control Flow
`main` is the primary compile-test entry point; it sequences representative expressions rather than implementing runtime behavior.

## Dependencies
depends mainly on the Rust standard library and the compile-test harness.

## Integration Points
compile-test directives are embedded, including `//~^ ERROR: large size difference between variants`; runs with a colocated `clippy.toml` or inherited UI-TOML fixture configuration; integrates with Clippy UI testing through expected diagnostics, revisions, and stderr normalization.

## Risks
configuration key defaults or TOML parsing changes can change whether diagnostics are emitted; small syntax edits may intentionally affect exact diagnostic spans and suggestion applicability.

## Test/Build Signals
the `//@` and `//~` comments are compile-test signals for revisions, auxiliary builds, and diagnostic expectations; passing behavior is checked by the Clippy UI-TOML test harness using this source plus directory configuration; source size is 154 bytes across 11 lines.
