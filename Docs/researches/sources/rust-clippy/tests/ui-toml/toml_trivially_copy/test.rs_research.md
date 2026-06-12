# Research: sources/rust-clippy/tests/ui-toml/toml_trivially_copy/test.rs

## Purpose
UI-TOML fixture that exercises Clippy behavior under the local `clippy.toml` configuration for this test directory; directly names Clippy lints such as `trivially_copy_pass_by_ref`, and `needless_pass_by_ref_mut`.

## Important APIs/Data Structures
functions: `good`, `bad`, and `main`; structs: `Foo`, and `Bar`; crate/item attributes include `warn(clippy::trivially_copy_pass_by_ref)`, `allow(clippy::needless_pass_by_ref_mut)`, and `derive(Copy, Clone)`.

## Control Flow
`main` is the primary compile-test entry point; it sequences representative expressions rather than implementing runtime behavior; helper functions provide alternate lint contexts, generic signatures, trait methods, or suppression cases.

## Dependencies
depends mainly on the Rust standard library and the compile-test harness.

## Integration Points
compile-test directives are embedded, including `//@normalize-stderr-test: "\(\d+ byte\)" -> "(N byte)"`, `//@normalize-stderr-test: "\(limit: \d+ byte\)" -> "(limit: N byte)"`, `//@no-rustfix`, `//~^ trivially_copy_pass_by_ref`, and `//~| trivially_copy_pass_by_ref`; runs with a colocated `clippy.toml` or inherited UI-TOML fixture configuration; integrates with Clippy UI testing through expected diagnostics, revisions, and stderr normalization.

## Risks
renaming or reclassifying the referenced lint names would require fixture and expected-output updates; configuration key defaults or TOML parsing changes can change whether diagnostics are emitted; small syntax edits may intentionally affect exact diagnostic spans and suggestion applicability.

## Test/Build Signals
the `//@` and `//~` comments are compile-test signals for revisions, auxiliary builds, and diagnostic expectations; crate-level lint attributes configure which Clippy or rustc diagnostics should be active; passing behavior is checked by the Clippy UI-TOML test harness using this source plus directory configuration; source size is 576 bytes across 23 lines.
