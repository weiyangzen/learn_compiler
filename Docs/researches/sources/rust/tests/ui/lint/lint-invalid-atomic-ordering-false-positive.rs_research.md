# Research: sources/rust/tests/ui/lint/lint-invalid-atomic-ordering-false-positive.rs

## Purpose
lint-invalid-atomic-ordering-false-positive.rs is a check-pass UI test for Rust UI lint coverage. It exercises invalid_atomic_ordering, check_pass behavior using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- referenced APIs/types: AtomicUsize, Ordering
- declared items: use std, trait Foo, fn store, impl Foo, fn store, fn main

## Control Flow
- Source-level flow centers on looping/control-flow constructs, impl placement and method resolution.
- Key declarations encountered by the compiler include use std, trait Foo, fn store, impl Foo, fn store, fn main.
- Because there are no inline expected diagnostics, the test primarily verifies that compilation reaches the requested pass/run mode without unexpected lint failures.

## Dependencies
- imports: use std::sync::atomic::{AtomicUsize, Ordering}
- standard library/core APIs are referenced directly

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.

## Risks
- atomic ordering validation depends on recognizing both method semantics and constant orderings

## Test/Build Signals
- UI directives: //@ only-x86_64; //@ check-pass
- No inline `//~` diagnostics; success is inferred from check-pass/run-pass or absence of unexpected lint output.
