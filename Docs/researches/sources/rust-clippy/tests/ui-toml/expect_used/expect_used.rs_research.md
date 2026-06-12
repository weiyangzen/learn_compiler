# Research: sources/rust-clippy/tests/ui-toml/expect_used/expect_used.rs

## Purpose
UI-TOML fixture that exercises Clippy behavior under the local `clippy.toml` configuration for this test directory; directly names Clippy lints such as `expect_used`, and `unnecessary_literal_unwrap`.

## Important APIs/Data Structures
functions: `expect_option`, `expect_result`, `main`, `test_expect_option`, `test_expect_result`, `test_fn`, and `util`; crate/item attributes include `warn(clippy::expect_used)`, `allow(clippy::unnecessary_literal_unwrap)`, `test`, and `cfg(test)`.

## Control Flow
`main` is the primary compile-test entry point; it sequences representative expressions rather than implementing runtime behavior; helper functions provide alternate lint contexts, generic signatures, trait methods, or suppression cases.

## Dependencies
uses cfg gates `test`.

## Integration Points
compile-test directives are embedded, including `//@compile-flags: --test`, and `//~^ expect_used`; runs with a colocated `clippy.toml` or inherited UI-TOML fixture configuration; integrates with Clippy UI testing through expected diagnostics, revisions, and stderr normalization.

## Risks
renaming or reclassifying the referenced lint names would require fixture and expected-output updates; configuration key defaults or TOML parsing changes can change whether diagnostics are emitted; small syntax edits may intentionally affect exact diagnostic spans and suggestion applicability.

## Test/Build Signals
the `//@` and `//~` comments are compile-test signals for revisions, auxiliary builds, and diagnostic expectations; crate-level lint attributes configure which Clippy or rustc diagnostics should be active; passing behavior is checked by the Clippy UI-TOML test harness using this source plus directory configuration; source size is 1048 bytes across 54 lines.
