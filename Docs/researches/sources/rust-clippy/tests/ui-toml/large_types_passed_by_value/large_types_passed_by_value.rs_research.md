# Research: sources/rust-clippy/tests/ui-toml/large_types_passed_by_value/large_types_passed_by_value.rs

## Purpose
UI-TOML fixture that exercises Clippy behavior under the local `clippy.toml` configuration for this test directory; directly names Clippy lints such as `large_types_passed_by_value`.

## Important APIs/Data Structures
functions: `f`, `f2`, and `main`; crate/item attributes include `warn(clippy::large_types_passed_by_value)`.

## Control Flow
`main` is the primary compile-test entry point; it sequences representative expressions rather than implementing runtime behavior; helper functions provide alternate lint contexts, generic signatures, trait methods, or suppression cases.

## Dependencies
depends mainly on the Rust standard library and the compile-test harness.

## Integration Points
compile-test directives are embedded, including `//~^ ERROR: this argument (513 byte) is passed by value`; runs with a colocated `clippy.toml` or inherited UI-TOML fixture configuration; integrates with Clippy UI testing through expected diagnostics, revisions, and stderr normalization.

## Risks
renaming or reclassifying the referenced lint names would require fixture and expected-output updates; configuration key defaults or TOML parsing changes can change whether diagnostics are emitted; small syntax edits may intentionally affect exact diagnostic spans and suggestion applicability.

## Test/Build Signals
the `//@` and `//~` comments are compile-test signals for revisions, auxiliary builds, and diagnostic expectations; crate-level lint attributes configure which Clippy or rustc diagnostics should be active; passing behavior is checked by the Clippy UI-TOML test harness using this source plus directory configuration; source size is 164 bytes across 7 lines.
