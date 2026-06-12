# Research: sources/rust/tests/ui/lint/lint-unconditional-recursion.rs

## Purpose
lint-unconditional-recursion.rs is a diagnostic-emitting UI test for Rust UI lint coverage. It exercises unconditional_recursion using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: unconditional_recursion, dead_code
- crate attributes: #![deny(unconditional_recursion)], #![allow(dead_code)]
- referenced APIs/types: Box, Option, None
- declared items: fn foo, fn bar, fn baz, fn qux, fn quz, trait Foo, plus 2 more

## Control Flow
- Source-level flow centers on macro expansion, looping/control-flow constructs, impl placement and method resolution, constant/static item handling.
- Key declarations encountered by the compiler include fn foo, fn bar, fn baz, fn qux, fn quz, trait Foo, plus 2 more.
- The first diagnostic expectation is `fn foo() { //~ ERROR function cannot return without recursing`, anchoring the lint flow for this test.

## Dependencies
- standard library/core APIs are referenced directly

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change

## Test/Build Signals
- Expected diagnostics: ERROR=18
