# Research: sources/rust-clippy/tests/ui-toml/macro_metavars_in_unsafe/private/test.rs

## Purpose
UI-TOML fixture that exercises Clippy behavior under the local `clippy.toml` configuration for this test directory; directly names Clippy lints such as `macro_metavars_in_unsafe`.

## Important APIs/Data Structures
functions: `main`; macro invocations/definitions: `macro_rules!`, `dbg!`, and `mac!`; crate/item attributes include `warn(clippy::macro_metavars_in_unsafe)`.

## Control Flow
`main` is the primary compile-test entry point; it sequences representative expressions rather than implementing runtime behavior; macro definitions or expansions create syntax that the lint must inspect after expansion.

## Dependencies
depends mainly on the Rust standard library and the compile-test harness.

## Integration Points
compile-test directives are embedded, including `//~^ ERROR: this macro expands metavariables in an unsafe block`; runs with a colocated `clippy.toml` or inherited UI-TOML fixture configuration; integrates with Clippy UI testing through expected diagnostics, revisions, and stderr normalization.

## Risks
renaming or reclassifying the referenced lint names would require fixture and expected-output updates; configuration key defaults or TOML parsing changes can change whether diagnostics are emitted; small syntax edits may intentionally affect exact diagnostic spans and suggestion applicability.

## Test/Build Signals
the `//@` and `//~` comments are compile-test signals for revisions, auxiliary builds, and diagnostic expectations; crate-level lint attributes configure which Clippy or rustc diagnostics should be active; passing behavior is checked by the Clippy UI-TOML test harness using this source plus directory configuration; source size is 314 bytes across 15 lines.
