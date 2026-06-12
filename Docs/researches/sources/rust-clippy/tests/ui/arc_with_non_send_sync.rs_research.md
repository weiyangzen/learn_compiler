# Research: sources/rust-clippy/tests/ui/arc_with_non_send_sync.rs

## Purpose
Clippy UI fixture for compile-test diagnostics and suggestion stability; directly names Clippy lints such as `arc_with_non_send_sync`.

## Important APIs/Data Structures
functions: `foo`, `issue11076`, `issue11232`, and `main`; macro invocations/definitions: `external!`, and `with_span!`; crate/item attributes include `warn(clippy::arc_with_non_send_sync)`, `allow(unused_variables)`, and `macro_use`.

## Control Flow
`main` is the primary compile-test entry point; it sequences representative expressions rather than implementing runtime behavior; helper functions provide alternate lint contexts, generic signatures, trait methods, or suppression cases.

## Dependencies
uses `std::cell::RefCell`, `std::ptr::{null, null_mut}`, and `std::sync::{Arc, Mutex}`; extern crates `proc_macros`.

## Integration Points
compile-test directives are embedded, including `//@aux-build:proc_macros.rs`, and `//~^ arc_with_non_send_sync`; integrates with Clippy UI testing through expected diagnostics, revisions, and stderr normalization.

## Risks
renaming or reclassifying the referenced lint names would require fixture and expected-output updates; small syntax edits may intentionally affect exact diagnostic spans and suggestion applicability.

## Test/Build Signals
the `//@` and `//~` comments are compile-test signals for revisions, auxiliary builds, and diagnostic expectations; crate-level lint attributes configure which Clippy or rustc diagnostics should be active; passing behavior is checked by the regular Clippy UI compile-test harness and expected output files; source size is 980 bytes across 44 lines.
