# Research: sources/rust/tests/ui/lint/lint-incoherent-auto-trait-objects.rs

## Purpose
lint-incoherent-auto-trait-objects.rs is a diagnostic-emitting UI test for Rust UI lint coverage. It exercises the lint behavior encoded by the file name and attributes using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- declared items: trait Foo, impl Foo, impl Foo, impl Foo, impl Foo, impl Foo, plus 1 more

## Control Flow
- Source-level flow centers on looping/control-flow constructs, impl placement and method resolution.
- Key declarations encountered by the compiler include trait Foo, impl Foo, impl Foo, impl Foo, impl Foo, impl Foo, plus 1 more.
- The first diagnostic expectation is `//~^ ERROR conflicting implementations`, anchoring the lint flow for this test.

## Dependencies
- self-contained crate with no explicit external dependency beyond the compiler and standard prelude

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change

## Test/Build Signals
- Expected diagnostics: ERROR=3
