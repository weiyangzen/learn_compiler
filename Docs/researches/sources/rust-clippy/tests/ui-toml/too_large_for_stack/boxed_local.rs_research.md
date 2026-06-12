# Research: sources/rust-clippy/tests/ui-toml/too_large_for_stack/boxed_local.rs

## Purpose
UI-TOML fixture that exercises Clippy behavior under the local `clippy.toml` configuration for this test directory; its path and item names target the `too_large_for_stack` scenario.

## Important APIs/Data Structures
functions: `f`, `f2`, and `main`.

## Control Flow
`main` is the primary compile-test entry point; it sequences representative expressions rather than implementing runtime behavior; helper functions provide alternate lint contexts, generic signatures, trait methods, or suppression cases.

## Dependencies
depends mainly on the Rust standard library and the compile-test harness.

## Integration Points
compile-test directives are embedded, including `//~^ ERROR: local variable doesn't need to be boxed here`; runs with a colocated `clippy.toml` or inherited UI-TOML fixture configuration; integrates with Clippy UI testing through expected diagnostics, revisions, and stderr normalization.

## Risks
configuration key defaults or TOML parsing changes can change whether diagnostics are emitted; small syntax edits may intentionally affect exact diagnostic spans and suggestion applicability.

## Test/Build Signals
the `//@` and `//~` comments are compile-test signals for revisions, auxiliary builds, and diagnostic expectations; passing behavior is checked by the Clippy UI-TOML test harness using this source plus directory configuration; source size is 126 bytes across 5 lines.
