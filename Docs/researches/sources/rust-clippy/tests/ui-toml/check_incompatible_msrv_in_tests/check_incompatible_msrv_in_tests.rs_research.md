# Research: sources/rust-clippy/tests/ui-toml/check_incompatible_msrv_in_tests/check_incompatible_msrv_in_tests.rs

## Purpose
UI-TOML fixture that exercises Clippy behavior under the local `clippy.toml` configuration for this test directory; directly names Clippy lints such as `incompatible_msrv`, and `msrv`.

## Important APIs/Data Structures
functions: `main`, `test`, and `helper`; crate/item attributes include `warn(clippy::incompatible_msrv)`, `feature(custom_inner_attributes)`, `clippy::msrv = "1.3.0"`, `test`, and `cfg(test)`.

## Control Flow
`main` is the primary compile-test entry point; it sequences representative expressions rather than implementing runtime behavior; helper functions provide alternate lint contexts, generic signatures, trait methods, or suppression cases.

## Dependencies
uses `std::thread::sleep`, `std::time::Duration`, and `super::*`; requires nightly features declared at crate level; uses cfg gates `test`.

## Integration Points
compile-test directives are embedded, including `//@compile-flags: --test`, `//@revisions: default enabled`, `//@[enabled] rustc-env:CLIPPY_CONF_DIR=tests/ui-toml/check_incompatible_msrv_in_`, `//@[default] rustc-env:CLIPPY_CONF_DIR=tests/ui-toml/check_incompatible_msrv_in_`, and `//~^ incompatible_msrv`; runs with a colocated `clippy.toml` or inherited UI-TOML fixture configuration; integrates with Clippy UI testing through expected diagnostics, revisions, and stderr normalization.

## Risks
renaming or reclassifying the referenced lint names would require fixture and expected-output updates; configuration key defaults or TOML parsing changes can change whether diagnostics are emitted; nightly feature gates or target-specific directives make the fixture sensitive to compiler and platform support; small syntax edits may intentionally affect exact diagnostic spans and suggestion applicability.

## Test/Build Signals
the `//@` and `//~` comments are compile-test signals for revisions, auxiliary builds, and diagnostic expectations; crate-level lint attributes configure which Clippy or rustc diagnostics should be active; passing behavior is checked by the Clippy UI-TOML test harness using this source plus directory configuration; source size is 704 bytes across 31 lines.
