# Research: sources/rust-clippy/tests/ui/auxiliary/extern_fake_libc.rs

## Purpose
auxiliary crate used by neighboring UI tests to supply external items, macros, or proc-macro surfaces; directly names Clippy lints such as `missing_safety_doc`.

## Important APIs/Data Structures
functions: `getpid`, and `getpid_SAFE_TRUTH`; crate/item attributes include `allow(nonstandard_style)`, and `allow(clippy::missing_safety_doc, unused)`.

## Control Flow
helper functions provide alternate lint contexts, generic signatures, trait methods, or suppression cases.

## Dependencies
depends mainly on the Rust standard library and the compile-test harness.

## Integration Points
compiled as an auxiliary crate and consumed through `//@ aux-build` or extern-crate linkage by test crates.

## Risks
renaming or reclassifying the referenced lint names would require fixture and expected-output updates; public API changes here can silently break dependent UI tests that import the auxiliary crate; small syntax edits may intentionally affect exact diagnostic spans and suggestion applicability.

## Test/Build Signals
crate-level lint attributes configure which Clippy or rustc diagnostics should be active; passing behavior is checked by the regular Clippy UI compile-test harness and expected output files; source size is 213 bytes across 10 lines.
