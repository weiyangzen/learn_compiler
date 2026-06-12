# Research: sources/rust/tests/ui/lint/missing-debug-implementations-lint.rs

## Purpose
missing-debug-implementations-lint.rs is a diagnostic-emitting UI test for Rust UI lint coverage. It exercises missing_debug_implementations, unused, command-line lint levels using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: missing_debug_implementations, unused
- crate attributes: #![deny(missing_debug_implementations)], #![allow(unused)]
- item attributes: #[derive(Debug)], #[derive(Debug)], #[derive(Debug)]
- referenced APIs/types: Result, Ok
- declared items: use std, enum A, enum B, enum C, impl fmt, fn fmt, plus 2 more

## Control Flow
- Source-level flow centers on looping/control-flow constructs, impl placement and method resolution.
- Key declarations encountered by the compiler include use std, enum A, enum B, enum C, impl fmt, fn fmt, plus 2 more.
- The first diagnostic expectation is `pub enum A {} //~ ERROR type does not implement \`Debug\``, anchoring the lint flow for this test.

## Dependencies
- imports: use std::fmt
- standard library/core APIs are referenced directly

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change
- command-line lint caps/levels must stay aligned with crate attributes

## Test/Build Signals
- UI directives: //@ compile-flags: --crate-type lib
- Expected diagnostics: ERROR=2
