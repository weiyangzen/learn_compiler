# Research: sources/rust/tests/ui/lint/lint-overflowing-ops.rs

## Purpose
lint-overflowing-ops.rs is a diagnostic-emitting UI test for Rust UI lint coverage. It exercises overflowing_ops, command-line lint levels using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: arithmetic_overflow
- crate attributes: #![deny(arithmetic_overflow)]
- item attributes: #[cfg(target_pointer_width = "32")], #[cfg(target_pointer_width = "64")]
- declared items: const BITS, const BITS, use std, fn main

## Control Flow
- Source-level flow centers on constant/static item handling.
- Key declarations encountered by the compiler include const BITS, const BITS, use std, fn main.
- The first diagnostic expectation is `let _n = 1u8 << 8;   //~ ERROR: arithmetic operation will overflow`, anchoring the lint flow for this test.

## Dependencies
- imports: use std::thread
- standard library/core APIs are referenced directly

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change
- command-line lint caps/levels must stay aligned with crate attributes

## Test/Build Signals
- UI directives: //@ revisions: noopt opt opt_with_overflow_checks; //@ [noopt]compile-flags: -C opt-level=0 -Z deduplicate-diagnostics=yes; //@ [opt]compile-flags: -O; //@ [opt_with_overflow_checks]compile-flags: -C overflow-checks=on -O -Z deduplicate-diagnostics=yes; //@ build-fail; //@ normalize-stderr: "shift left by `(64|32)_usize`, which" -> "shift left by `%BITS%`, which"; //@ normalize-stderr: "shift right by `(64|32)_usize`, which" -> "shift right by `%BITS%`, which"
- Expected diagnostics: ERROR=203
- Revisioned test; outcomes may differ across named configurations.
