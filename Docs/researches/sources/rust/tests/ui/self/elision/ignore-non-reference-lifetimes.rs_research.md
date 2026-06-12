# Research: sources/rust/tests/ui/self/elision/ignore-non-reference-lifetimes.rs

## Purpose
`ignore-non-reference-lifetimes.rs` is a Rust compiler UI test for receiver lifetime elision validation. Rust UI coverage for explicit `self`, `Self`, receiver typing, arbitrary self types, object dispatch, and lifetime elision around method receivers. Its visible test surface includes struct `Foo`, impl `Foo<'b>`, fn `a`, fn `b`, struct `Foo2`, impl `Foo2<'a>`. It is driven by //@ check-pass, and its inline markers indicate a compile-fail or diagnostic-shape signal with 2 diagnostic expectation(s).

## Important APIs and Data Structures
- line 3: `struct` `Foo` declared as `struct Foo<'a>(&'a str);`
- line 5: `impl` `Foo<'b>` declared as `impl<'b> Foo<'b> {`
- line 6: `fn` `a` declared as `fn a<'a>(self: Self, a: &'a str) -> &str {`
- line 10: `fn` `b` declared as `fn b<'a>(self: Foo<'b>, a: &'a str) -> &str {`
- line 16: `struct` `Foo2` declared as `struct Foo2<'a>(&'a u32);`
- line 17: `impl` `Foo2<'a>` declared as `impl<'a> Foo2<'a> {`
- line 18: `fn` `foo` declared as `fn foo(self: &Self) -> &u32 { self.0 } // ok`
- line 19: `fn` `bar` declared as `fn bar(self: &Foo2<'a>) -> &u32 { self.0 } // ok (do not look into `Foo`)`
- line 20: `fn` `baz2` declared as `fn baz2(self: Self, arg: &u32) -> &u32 { arg } // use lt from `arg``
- line 21: `fn` `baz3` declared as `fn baz3(self: Foo2<'a>, arg: &u32) -> &u32 { arg } // use lt from `arg``
- line 24: `fn` `main` declared as `fn main() {}`

Directive and attribute surface:
- line 1: `//@ check-pass`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- No explicit `use` or `extern crate` dependency is declared; the file relies on local items, the Rust prelude, standard library defaults, compiler built-ins, or compiletest-provided context.
- Most dependencies are implicit rustc front-end rules, compiletest harness behavior, and the standard prelude.

## Integration Points
- The file lives in `sources/rust/tests/ui/self/elision` and contributes to the `self` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/self/elision/ignore-non-reference-lifetimes.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `Self`, `lifetime`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.

## Test and Build Signals
- Source size: 24 line(s); detected named item count: 11.
- Inline diagnostic expectations: 2 marker(s).
- Compiletest directives: //@ check-pass
- Representative diagnostics: line 7: `//~^ WARNING eliding a lifetime that's named elsewhere is confusing` | line 11: `//~^ WARNING eliding a lifetime that's named elsewhere is confusing`
- Source comments that document intent: line 7: `//~^ WARNING eliding a lifetime that's named elsewhere is confusing` | line 11: `//~^ WARNING eliding a lifetime that's named elsewhere is confusing`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
