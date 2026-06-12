# Research: sources/rust/tests/ui/lint/lint-invalid-atomic-ordering-exchange-weak.rs

## Purpose
lint-invalid-atomic-ordering-exchange-weak.rs is a diagnostic-emitting UI test for Rust UI lint coverage. It exercises invalid_atomic_ordering using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- referenced APIs/types: AtomicPtr, Ordering
- declared items: use std, fn main

## Control Flow
- Source-level flow centers on top-level item checking and lint-level propagation.
- Key declarations encountered by the compiler include use std, fn main.
- The first diagnostic expectation is `//~^ ERROR \`compare_exchange_weak\`'s failure ordering may not be \`Release\` or \`AcqRel\``, anchoring the lint flow for this test.

## Dependencies
- imports: use std::sync::atomic::{AtomicPtr, Ordering}
- standard library/core APIs are referenced directly

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change
- atomic ordering validation depends on recognizing both method semantics and constant orderings

## Test/Build Signals
- UI directives: //@ only-x86_64
- Expected diagnostics: ERROR=10
