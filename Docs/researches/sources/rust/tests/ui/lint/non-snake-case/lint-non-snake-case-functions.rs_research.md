# Research: sources/rust/tests/ui/lint/non-snake-case/lint-non-snake-case-functions.rs

## Purpose
lint-non-snake-case-functions.rs is a diagnostic-emitting UI test for non_snake_case lint coverage. It exercises non_snake_case using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: non_snake_case, dead_code
- crate attributes: #![deny(non_snake_case)], #![allow(dead_code)]
- declared items: struct Foo, impl Foo, fn Foo_Method, fn foo__method, fn xyZ, fn render_HTML, plus 2 more

## Control Flow
- Source-level flow centers on looping/control-flow constructs, impl placement and method resolution.
- Key declarations encountered by the compiler include struct Foo, impl Foo, fn Foo_Method, fn foo__method, fn xyZ, fn render_HTML, plus 2 more.
- The first diagnostic expectation is `//~^ ERROR method \`Foo_Method\` should have a snake case name`, anchoring the lint flow for this test.

## Dependencies
- self-contained crate with no explicit external dependency beyond the compiler and standard prelude

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change

## Test/Build Signals
- Expected diagnostics: ERROR=9
