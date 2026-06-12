# Research: sources/rust-clippy/tests/ui/allow_attributes.rs

## Purpose
Clippy UI fixture for compile-test diagnostics and suggestion stability; directly names Clippy lints such as `allow_attributes`, `needless_borrow`, and `msrv`.

## Important APIs/Data Structures
functions: `ignore_external`, `a`, `ignore_proc_macro`, `ignore_inner_attr`, `msrv_1_81`, `msrv_1_80`, and `deny_allow_attributes`; structs: `T1`, `T2`, `T3`, `T4`, `CfgT`, `Allowed`, `Expected`, `Spaced`, `and`, and `IgnoreDerived`; macro invocations/definitions: `external!`, and `with_span!`; crate/item attributes include `allow(unused)`, `warn(clippy::allow_attributes)`, `no_main`, `allow(dead_code)`, `deny(clippy::needless_borrow)`, `warn(clippy::needless_borrow)`, `cfg_attr(panic = "unwind", allow(dead_code))`, and `allow(clippy::allow_attributes, unused)`.

## Control Flow
helper functions provide alternate lint contexts, generic signatures, trait methods, or suppression cases; branching and loop constructs are intentionally shaped to expose the lint edge cases.

## Dependencies
uses `proc_macros::{external, with_span}`; extern crates `proc_macros`.

## Integration Points
compile-test directives are embedded, including `//@aux-build:proc_macros.rs`, `//@aux-build:proc_macro_derive.rs`, and `//~^ allow_attributes`; integrates with Clippy UI testing through expected diagnostics, revisions, and stderr normalization.

## Risks
renaming or reclassifying the referenced lint names would require fixture and expected-output updates; small syntax edits may intentionally affect exact diagnostic spans and suggestion applicability.

## Test/Build Signals
the `//@` and `//~` comments are compile-test signals for revisions, auxiliary builds, and diagnostic expectations; crate-level lint attributes configure which Clippy or rustc diagnostics should be active; passing behavior is checked by the regular Clippy UI compile-test harness and expected output files; source size is 1772 bytes across 82 lines.
