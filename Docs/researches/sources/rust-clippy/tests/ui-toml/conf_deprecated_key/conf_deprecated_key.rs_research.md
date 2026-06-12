# Research: sources/rust-clippy/tests/ui-toml/conf_deprecated_key/conf_deprecated_key.rs

## Purpose
UI-TOML fixture that exercises Clippy behavior under the local `clippy.toml` configuration for this test directory; directly names Clippy lints such as `cognitive_complexity`.

## Important APIs/Data Structures
functions: `main`, and `cognitive_complexity`; macro invocations/definitions: `vec!`, and `println!`; crate/item attributes include `warn(clippy::cognitive_complexity)`.

## Control Flow
`main` is the primary compile-test entry point; it sequences representative expressions rather than implementing runtime behavior; helper functions provide alternate lint contexts, generic signatures, trait methods, or suppression cases; branching and loop constructs are intentionally shaped to expose the lint edge cases.

## Dependencies
depends mainly on the Rust standard library and the compile-test harness.

## Integration Points
compile-test directives are embedded, including `//~^ cognitive_complexity`; runs with a colocated `clippy.toml` or inherited UI-TOML fixture configuration; integrates with Clippy UI testing through expected diagnostics, revisions, and stderr normalization.

## Risks
renaming or reclassifying the referenced lint names would require fixture and expected-output updates; configuration key defaults or TOML parsing changes can change whether diagnostics are emitted; small syntax edits may intentionally affect exact diagnostic spans and suggestion applicability.

## Test/Build Signals
the `//@` and `//~` comments are compile-test signals for revisions, auxiliary builds, and diagnostic expectations; passing behavior is checked by the Clippy UI-TOML test harness using this source plus directory configuration; source size is 221 bytes across 12 lines.
