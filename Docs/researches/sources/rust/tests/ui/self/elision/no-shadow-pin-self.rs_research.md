# Research: sources/rust/tests/ui/self/elision/no-shadow-pin-self.rs

## Purpose
`no-shadow-pin-self.rs` is a Rust compiler UI test for receiver lifetime elision validation. Rust UI coverage for explicit `self`, `Self`, receiver typing, arbitrary self types, object dispatch, and lifetime elision around method receivers. Its visible test surface includes trait `Trait`, fn `method`, impl `Trait for Pin<P>`, fn `method`, fn `main`. It is driven by default compiletest behavior, and its inline markers indicate a compile-fail or diagnostic-shape signal with 2 diagnostic expectation(s).

## Important APIs and Data Structures
- line 2: `trait` `Trait` declared as `trait Trait {`
- line 3: `fn` `method` declared as `fn method<'a>(self: Pin<&Self>, f: &'a u32) -> &'a u32 {`
- line 8: `impl` `Trait for Pin<P>` declared as `impl<P> Trait for Pin<P> {`
- line 10: `fn` `method` declared as `fn method(self: Pin<&Self>, f: &u32) -> &u32 {`
- line 17: `fn` `main` declared as `fn main() {}`

Directive and attribute surface:
- No compiletest directives or Rust attributes were detected in this source file.

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- line 1: `use std::pin::Pin`
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/self/elision` and contributes to the `self` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/self/elision/no-shadow-pin-self.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `Self`, `lifetime`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.

## Test and Build Signals
- Source size: 17 line(s); detected named item count: 5.
- Inline diagnostic expectations: 2 marker(s).
- Compiletest directives: none visible; default UI behavior applies.
- Representative diagnostics: line 11: `//~^ ERROR `impl` item signature doesn't match `trait`` | line 13: `//~^ ERROR lifetime may not live long enough`
- Source comments that document intent: line 9: `// This should not hide `&Self`, which would cause this to compile.` | line 11: `//~^ ERROR `impl` item signature doesn't match `trait`` | line 13: `//~^ ERROR lifetime may not live long enough`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
