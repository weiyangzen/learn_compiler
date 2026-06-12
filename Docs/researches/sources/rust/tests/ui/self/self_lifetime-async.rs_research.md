# Research: sources/rust/tests/ui/self/self_lifetime-async.rs

## Purpose
`self_lifetime-async.rs` is a Rust compiler UI test for explicit self and method receiver validation. Rust UI coverage for explicit `self`, `Self`, receiver typing, arbitrary self types, object dispatch, and lifetime elision around method receivers. Its visible test surface includes struct `Foo`, impl `Foo<'a>`, fn `foo`, type `Alias`, impl `Alias`, fn `bar`. It is driven by //@ check-pass, //@ edition:2018, and its inline markers indicate a compile-fail or diagnostic-shape signal with 2 diagnostic expectation(s).

## Important APIs and Data Structures
- line 4: `struct` `Foo` declared as `struct Foo<'a>(&'a ());`
- line 5: `impl` `Foo<'a>` declared as `impl<'a> Foo<'a> {`
- line 6: `fn` `foo` declared as `async fn foo<'b>(self: &'b Foo<'a>) -> &() { self.0 }`
- line 10: `type` `Alias` declared as `type Alias = Foo<'static>;`
- line 11: `impl` `Alias` declared as `impl Alias {`
- line 12: `fn` `bar` declared as `async fn bar<'a>(self: &Alias, arg: &'a ()) -> &() { arg }`
- line 16: `fn` `main` declared as `fn main() {}`

Directive and attribute surface:
- line 1: `//@ check-pass`
- line 2: `//@ edition:2018`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- No explicit `use` or `extern crate` dependency is declared; the file relies on local items, the Rust prelude, standard library defaults, compiler built-ins, or compiletest-provided context.
- Most dependencies are implicit rustc front-end rules, compiletest harness behavior, and the standard prelude.

## Integration Points
- The file lives in `sources/rust/tests/ui/self` and contributes to the `self` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/self/self_lifetime-async.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `lifetime`, `async`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.

## Test and Build Signals
- Source size: 16 line(s); detected named item count: 7.
- Inline diagnostic expectations: 2 marker(s).
- Compiletest directives: //@ check-pass; //@ edition:2018
- Representative diagnostics: line 7: `//~^ WARNING eliding a lifetime that's named elsewhere is confusing` | line 13: `//~^ WARNING eliding a lifetime that's named elsewhere is confusing`
- Source comments that document intent: line 7: `//~^ WARNING eliding a lifetime that's named elsewhere is confusing` | line 13: `//~^ WARNING eliding a lifetime that's named elsewhere is confusing`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
