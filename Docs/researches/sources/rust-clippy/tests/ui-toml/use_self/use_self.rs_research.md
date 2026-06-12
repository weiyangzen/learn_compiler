# Research: sources/rust-clippy/tests/ui-toml/use_self/use_self.rs

## Purpose
UI-TOML fixture that exercises Clippy behavior under the local `clippy.toml` configuration for this test directory; directly names Clippy lints such as `use_self`.

## Important APIs/Data Structures
functions: `main`, and `x`; structs: `Basic`; crate/item attributes include `warn(clippy::use_self)`.

## Control Flow
`main` is the primary compile-test entry point; it sequences representative expressions rather than implementing runtime behavior; helper functions provide alternate lint contexts, generic signatures, trait methods, or suppression cases.

## Dependencies
depends mainly on the Rust standard library and the compile-test harness.

## Integration Points
compile-test directives are embedded, including `//@revisions: default disabled`, `//@[disabled] rustc-env:CLIPPY_CONF_DIR=tests/ui-toml/use_self/disabled`, `//@[default] rustc-env:CLIPPY_CONF_DIR=tests/ui-toml/use_self/default`, `//~[default]^ use_self`, and `//~[default,disabled]^ use_self`; runs with a colocated `clippy.toml` or inherited UI-TOML fixture configuration; integrates with Clippy UI testing through expected diagnostics, revisions, and stderr normalization.

## Risks
renaming or reclassifying the referenced lint names would require fixture and expected-output updates; configuration key defaults or TOML parsing changes can change whether diagnostics are emitted; small syntax edits may intentionally affect exact diagnostic spans and suggestion applicability.

## Test/Build Signals
the `//@` and `//~` comments are compile-test signals for revisions, auxiliary builds, and diagnostic expectations; crate-level lint attributes configure which Clippy or rustc diagnostics should be active; passing behavior is checked by the Clippy UI-TOML test harness using this source plus directory configuration; source size is 364 bytes across 17 lines.
