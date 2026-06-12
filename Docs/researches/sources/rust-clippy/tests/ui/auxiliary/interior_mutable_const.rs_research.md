# Research: sources/rust-clippy/tests/ui/auxiliary/interior_mutable_const.rs

## Purpose
auxiliary crate used by neighboring UI tests to supply external items, macros, or proc-macro surfaces; directly names Clippy lints such as `declare_interior_mutable_const`.

## Important APIs/Data Structures
structs: `Wrapper`; enums: `Private`; crate/item attributes include `allow(clippy::declare_interior_mutable_const)`.

## Control Flow
control flow is minimal; compile-test value comes from declarations and static analysis-visible syntax.

## Dependencies
uses `std::sync::atomic::AtomicUsize`.

## Integration Points
compiled as an auxiliary crate and consumed through `//@ aux-build` or extern-crate linkage by test crates.

## Risks
renaming or reclassifying the referenced lint names would require fixture and expected-output updates; public API changes here can silently break dependent UI tests that import the auxiliary crate; small syntax edits may intentionally affect exact diagnostic spans and suggestion applicability.

## Test/Build Signals
crate-level lint attributes configure which Clippy or rustc diagnostics should be active; passing behavior is checked by the regular Clippy UI compile-test harness and expected output files; source size is 547 bytes across 16 lines.
