# Research: sources/rust/tests/ui/span/borrowck-call-is-borrow-issue-12224.rs

## Purpose
`borrowck-call-is-borrow-issue-12224.rs` is a Rust compiler UI test for diagnostic span regression validation. Rust UI coverage for diagnostic span quality across borrow checking, drop checking, trait impl errors, feature gates, imports, and error codes. Its visible test surface includes type `Fn`, struct `Test`, fn `call`, fn `test1`, fn `test2`, fn `test3`. It is driven by default compiletest behavior, and its inline markers indicate a compile-fail or diagnostic-shape signal with 5 diagnostic expectation(s).

## Important APIs and Data Structures
- line 5: `type` `Fn` declared as `type Fn<'a> = Box<dyn FnMut() + 'a>;`
- line 7: `struct` `Test` declared as `struct Test<'a> {`
- line 11: `fn` `call` declared as `fn call<F>(mut f: F) where F: FnMut(Fn) {`
- line 18: `fn` `test1` declared as `fn test1() {`
- line 24: `fn` `test2` declared as `fn test2<F>(f: &F) where F: FnMut() {`
- line 29: `fn` `test3` declared as `fn test3<F>(f: &mut F) where F: FnMut() {`
- line 33: `fn` `test4` declared as `fn test4(f: &Test) {`
- line 38: `fn` `test5` declared as `fn test5(f: &mut Test) {`
- line 42: `fn` `test6` declared as `fn test6() {`
- line 49: `fn` `test7` declared as `fn test7() {`
- line 50: `fn` `foo` declared as `fn foo<F>(_: F) where F: FnMut(Box<dyn FnMut(isize)>, isize) {}`
- line 62: `fn` `main` declared as `fn main() {}`

Directive and attribute surface:
- line 1: `#![feature(fn_traits)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- line 20: `a.call_mut(());`
- line 34: `f.f.call_mut(())`
- line 39: `f.f.call_mut(())`
- line 53: `let _ = s.len();`

## Dependencies
- No explicit `use` or `extern crate` dependency is declared; the file relies on local items, the Rust prelude, standard library defaults, compiler built-ins, or compiletest-provided context.
- Most dependencies are implicit rustc front-end rules, compiletest harness behavior, and the standard prelude.

## Integration Points
- The file lives in `sources/rust/tests/ui/span` and contributes to the `span` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/span/borrowck-call-is-borrow-issue-12224.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `feature`, `dyn`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.
- Span-focused tests are sensitive to parser, HIR lowering, MIR borrow-check, and suggestion-label movement.

## Test and Build Signals
- Source size: 62 line(s); detected named item count: 12.
- Inline diagnostic expectations: 5 marker(s).
- Compiletest directives: none visible; default UI behavior applies.
- Attributes/features: #![feature(fn_traits)]
- Representative diagnostics: line 13: `//~^ ERROR: cannot borrow `f` as mutable more than once` | line 26: `//~^ ERROR cannot borrow `*f` as mutable, as it is behind a `&` reference` | line 35: `//~^ ERROR: cannot borrow `f.f` as mutable, as it is behind a `&` reference` | line 56: `//~^ ERROR cannot move out of `f` because it is borrowed` | line 58: `//~^ ERROR cannot move out of `f`, a captured variable in an `FnMut` closure`
- Source comments that document intent: line 3: `// Ensure that invoking a closure counts as a unique immutable borrow` | line 13: `//~^ ERROR: cannot borrow `f` as mutable more than once` | line 26: `//~^ ERROR cannot borrow `*f` as mutable, as it is behind a `&` reference` | line 35: `//~^ ERROR: cannot borrow `f.f` as mutable, as it is behind a `&` reference`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
