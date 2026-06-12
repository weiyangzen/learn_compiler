# Research: sources/rust/tests/ui/lint/ptr_null_checks.rs

## Purpose
ptr_null_checks.rs is a check-pass UI test for Rust UI lint coverage. It exercises ptr_null_checks, check_pass behavior using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- referenced APIs/types: NonNull, extern
- declared items: use std, fn c_fn, fn static_i32, fn main, const ZPTR, const NOT_ZPTR

## Control Flow
- Source-level flow centers on FFI declarations, constant/static item handling.
- Key declarations encountered by the compiler include use std, fn c_fn, fn static_i32, fn main, const ZPTR, const NOT_ZPTR.
- The first diagnostic expectation is `//~^ WARN function pointers are not nullable`, anchoring the lint flow for this test.

## Dependencies
- imports: use std::ptr
- standard library/core APIs are referenced directly

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.
- Touches tool-lint registration/expectation paths rather than only built-in lint names.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change

## Test/Build Signals
- UI directives: //@ check-pass
- Expected diagnostics: WARN=27
