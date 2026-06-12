# Research: sources/rust/tests/ui/lint/lint-impl-fn.rs

## Purpose
lint-impl-fn.rs is a diagnostic-emitting UI test for Rust UI lint coverage. It exercises the lint behavior encoded by the file name and attributes using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: while_true, dead_code
- crate attributes: #![allow(while_true)], #![allow(dead_code)]
- item attributes: #[deny(while_true)], #[deny(while_true)], #[allow(while_true)], #[deny(while_true)], #[deny(while_true)]
- declared items: struct A, impl A, fn foo, fn bar, mod foo, struct B, plus 2 more

## Control Flow
- Source-level flow centers on macro expansion, looping/control-flow constructs, impl placement and method resolution.
- Key declarations encountered by the compiler include struct A, impl A, fn foo, fn bar, mod foo, struct B, plus 2 more.
- The first diagnostic expectation is `fn bar(&self) { while true {} } //~ ERROR: infinite loops`, anchoring the lint flow for this test.

## Dependencies
- self-contained crate with no explicit external dependency beyond the compiler and standard prelude

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change

## Test/Build Signals
- Expected diagnostics: ERROR=3
