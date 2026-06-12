# Research: sources/rust/library/alloctests/tests/borrow.rs

## Purpose
Tests conversions from `Cow` to reference-counted and owned shared forms across slice-like borrowed data. It also validates const construction of `Cow`.

## Important APIs/Data Structures
Macro `test_from_cow!` expands conversion checks. The tests use `Cow`, `Rc`, `Arc`, `CStr`, `OsStr`, `Path`, borrowed strings/slices, and `Cow::is_borrowed`/const values.

## Control Flow
Each conversion test creates a borrowed `Cow`, converts it into `Rc` or `Arc` style owned targets, and checks that the resulting value matches the original borrowed data. `cow_const` validates that borrowed `Cow` can be used in const context.

## Dependencies
Imports `std::borrow::Cow`, `std::ffi::{CStr, OsStr}`, `std::path::Path`, `std::rc::Rc`, and `std::sync::Arc`.

## Integration Points
Covers `alloc::borrow` and conversion implementations that bridge borrowed data to allocation-backed ownership. It sits near `cow_str.rs`, which focuses on string concatenation behavior.

## Risks
Platform-specific `OsStr` representation can affect edge cases, though this test uses simple data. Macro expansion hides the exact target type combinations. Const behavior depends on nightly feature gates from the root.

## Test/Build Signals
Pass/fail assertions verify conversion equality and borrowed const state. Build failures indicate changed `Cow` conversion or const APIs.
