# Research: sources/rust-clippy/tests/ui/allow_attributes_without_reason.rs

## Purpose
Clippy UI fixture for compile-test diagnostics and suggestion stability; directly names Clippy lints such as `allow_attributes_without_reason`, `duplicated_attributes`, and `msrv`.

## Important APIs/Data Structures
functions: `main`, `a`, `b`, `trigger_fp_option`, `trigger_fp_result`, `msrv_1_81`, and `msrv_1_80`; macro invocations/definitions: `external!`, and `with_span!`; crate/item attributes include `deny(clippy::allow_attributes_without_reason)`, `allow(unfulfilled_lint_expectations, clippy::duplicated_attributes)`, `allow(dead_code)`, `allow(dead_code, deprecated)`, `expect(dead_code)`, `allow(dead_code, reason = "This should be allowed")`, `warn(dyn_drop, reason = "Warnings can also have reasons")`, and `warn(deref_nullptr)`.

## Control Flow
`main` is the primary compile-test entry point; it sequences representative expressions rather than implementing runtime behavior; helper functions provide alternate lint contexts, generic signatures, trait methods, or suppression cases.

## Dependencies
uses `proc_macros::{external, with_span}`; extern crates `proc_macros`.

## Integration Points
compile-test directives are embedded, including `//@aux-build:proc_macros.rs`, and `//~^ allow_attributes_without_reason`; integrates with Clippy UI testing through expected diagnostics, revisions, and stderr normalization.

## Risks
renaming or reclassifying the referenced lint names would require fixture and expected-output updates; small syntax edits may intentionally affect exact diagnostic spans and suggestion applicability.

## Test/Build Signals
the `//@` and `//~` comments are compile-test signals for revisions, auxiliary builds, and diagnostic expectations; crate-level lint attributes configure which Clippy or rustc diagnostics should be active; passing behavior is checked by the regular Clippy UI compile-test harness and expected output files; source size is 1291 bytes across 59 lines.
