# Research: sources/rust/tests/ui/self/self_type_keyword.rs

## Purpose
`self_type_keyword.rs` is a Rust compiler UI test for explicit self and method receiver validation. Rust UI coverage for explicit `self`, `Self`, receiver typing, arbitrary self types, object dispatch, and lifetime elision around method receivers. Its visible test surface includes mod `foo`, struct `Self`, struct `Bar`, struct `Foo`, fn `main`, mod `m1`. It is driven by //@ edition:2015, and its inline markers indicate a compile-fail or diagnostic-shape signal with 12 diagnostic expectation(s).

## Important APIs and Data Structures
- line 2: `mod` `foo` declared as `mod foo {`
- line 3: `struct` `Self` declared as `struct Self;`
- line 7: `struct` `Bar` declared as `struct Bar<'Self>;`
- line 11: `struct` `Foo` declared as `struct Foo;`
- line 13: `fn` `main` declared as `pub fn main() {`
- line 28: `mod` `m1` declared as `mod m1 {`
- line 33: `mod` `m2` declared as `mod m2 {`
- line 38: `mod` `m3` declared as `mod m3 {`
- line 39: `trait` `Self` declared as `trait Self {}`

Directive and attribute surface:
- line 1: `//@ edition:2015`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- line 29: `extern crate core as Self`
- line 34: `use std::option::Option as Self`
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/self` and contributes to the `self` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/self/self_type_keyword.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `Self`, `extern`, `lifetime`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.

## Test and Build Signals
- Source size: 41 line(s); detected named item count: 9.
- Inline diagnostic expectations: 12 marker(s).
- Compiletest directives: //@ edition:2015
- Representative diagnostics: line 4: `//~^ ERROR expected identifier, found keyword `Self`` | line 8: `//~^ ERROR lifetimes cannot use keyword names` | line 9: `//~| ERROR parameter `'Self` is never used` | line 16: `//~^ ERROR expected identifier, found keyword `Self`` | line 18: `//~^ ERROR `mut` must be followed by a named binding`
- Source comments that document intent: line 4: `//~^ ERROR expected identifier, found keyword `Self`` | line 8: `//~^ ERROR lifetimes cannot use keyword names` | line 9: `//~| ERROR parameter `'Self` is never used` | line 16: `//~^ ERROR expected identifier, found keyword `Self``

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
