# Research: sources/rust/tests/ui/lint/lint-unconditional-drop-recursion.rs

## Purpose
lint-unconditional-drop-recursion.rs is a diagnostic-emitting UI test for Rust UI lint coverage. It exercises unconditional_recursion, unconditional_drop_recursion using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: unconditional_recursion, dead_code
- crate attributes: #![deny(unconditional_recursion)], #![allow(dead_code)]
- item attributes: #[derive(Default)]
- referenced APIs/types: drop, forget
- declared items: struct RecursiveDrop, impl Drop, fn drop, struct NotRecursiveDrop1, impl Drop, fn drop, plus 2 more

## Control Flow
- Source-level flow centers on looping/control-flow constructs, impl placement and method resolution.
- Key declarations encountered by the compiler include struct RecursiveDrop, impl Drop, fn drop, struct NotRecursiveDrop1, impl Drop, fn drop, plus 2 more.
- The first diagnostic expectation is `fn drop(&mut self) { //~ ERROR function cannot return without recursing`, anchoring the lint flow for this test.

## Dependencies
- standard library/core APIs are referenced directly

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change

## Test/Build Signals
- UI directives: //@ build-fail
- Expected diagnostics: ERROR=1
