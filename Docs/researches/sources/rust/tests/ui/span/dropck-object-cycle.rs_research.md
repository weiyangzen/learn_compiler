# Research: sources/rust/tests/ui/span/dropck-object-cycle.rs

## Purpose
`dropck-object-cycle.rs` is a Rust compiler UI test for diagnostic span regression validation. Rust UI coverage for diagnostic span quality across borrow checking, drop checking, trait impl errors, feature gates, imports, and error codes. Its visible test surface includes trait `Trait`, fn `long`, fn `short`, fn `object_invoke1`, trait `MakerTrait`, fn `mk`. It is driven by default compiletest behavior, and its inline markers indicate a compile-fail or diagnostic-shape signal with 1 diagnostic expectation(s).

## Important APIs and Data Structures
- line 6: `trait` `Trait` declared as `trait Trait<'a> {`
- line 7: `fn` `long` declared as `fn long(&'a self) -> isize;`
- line 8: `fn` `short` declared as `fn short<'b>(&'b self) -> isize;`
- line 11: `fn` `object_invoke1` declared as `fn object_invoke1<'d>(x: &'d dyn Trait<'d>) -> (isize, isize) { loop { } }`
- line 13: `trait` `MakerTrait` declared as `trait MakerTrait {`
- line 14: `fn` `mk` declared as `fn mk() -> Self;`
- line 17: `fn` `make_val` declared as `fn make_val<T:MakerTrait>() -> T {`
- line 21: `impl` `MakerTrait for Box<dyn Trait<'t>+'static>` declared as `impl<'t> MakerTrait for Box<dyn Trait<'t>+'static> {`
- line 22: `fn` `mk` declared as `fn mk() -> Box<dyn Trait<'t>+'static> { loop { } }`
- line 25: `fn` `main` declared as `pub fn main() {`

Directive and attribute surface:
- line 4: `#![allow(unused_variables)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- line 27: `assert_eq!(object_invoke1(&*m), (4,5));`

## Dependencies
- No explicit `use` or `extern crate` dependency is declared; the file relies on local items, the Rust prelude, standard library defaults, compiler built-ins, or compiletest-provided context.
- Most dependencies are implicit rustc front-end rules, compiletest harness behavior, and the standard prelude.

## Integration Points
- The file lives in `sources/rust/tests/ui/span` and contributes to the `span` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/span/dropck-object-cycle.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `dyn`, `Self`, `lifetime`, `drop`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.
- Span-focused tests are sensitive to parser, HIR lowering, MIR borrow-check, and suggestion-label movement.

## Test and Build Signals
- Source size: 47 line(s); detected named item count: 10.
- Inline diagnostic expectations: 1 marker(s).
- Compiletest directives: none visible; default UI behavior applies.
- Attributes/features: #![allow(unused_variables)]
- Representative diagnostics: line 28: `//~^ ERROR `*m` does not live long enough`
- Source comments that document intent: line 1: `// This test used to be part of a run-pass test, but revised outlives` | line 2: `// rule means that it no longer compiles.` | line 28: `//~^ ERROR `*m` does not live long enough` | line 30: `// the problem here is that the full type of `m` is`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
