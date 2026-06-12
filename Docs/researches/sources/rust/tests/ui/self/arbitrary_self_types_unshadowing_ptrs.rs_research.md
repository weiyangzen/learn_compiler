# Research: sources/rust/tests/ui/self/arbitrary_self_types_unshadowing_ptrs.rs

## Purpose
`arbitrary_self_types_unshadowing_ptrs.rs` is a Rust compiler UI test for arbitrary self type receiver validation. Rust UI coverage for explicit `self`, `Self`, receiver typing, arbitrary self types, object dispatch, and lifetime elision around method receivers. Its visible test surface includes struct `A`, impl `A`, fn `f`, fn `g`, fn `h`, fn `i`. It is driven by default compiletest behavior, and its inline markers indicate a compile-fail or diagnostic-shape signal with 7 diagnostic expectation(s).

## Important APIs and Data Structures
- line 4: `struct` `A` declared as `pub struct A;`
- line 8: `impl` `A` declared as `impl A {`
- line 9: `fn` `f` declared as `pub fn f(self: Wrapper<Self>) -> i32 { 1 }`
- line 10: `fn` `g` declared as `pub fn g(self: &Wrapper<Self>) -> i32 { 2 }`
- line 11: `fn` `h` declared as `pub fn h(self: &mut Wrapper<Self>) -> i32 { 3 }`
- line 12: `fn` `i` declared as `pub fn i(self: *const Wrapper<Self>) -> i32 { 4 }`
- line 16: `struct` `B` declared as `pub struct B;`
- line 18: `impl` `B` declared as `impl B {`
- line 19: `fn` `f` declared as `pub fn f(self: &Wrapper<Self>) -> i32 { 9 }`
- line 24: `struct` `C` declared as `pub struct C;`
- line 26: `impl` `C` declared as `impl C {`
- line 27: `fn` `f` declared as `pub fn f(self: &mut Wrapper<Self>) -> i32 { 10 }`
- line 28: `fn` `g` declared as `pub fn g(self: &mut Wrapper<Self>) -> i32 { 11 }`
- line 31: `struct` `Wrapper` declared as `pub struct Wrapper<T>(T);`
- line 33: `impl` `core::ops::Receiver for Wrapper<T>` declared as `impl<T> core::ops::Receiver for Wrapper<T> {`
- line 34: `type` `Target` declared as `type Target = T;`
- line 37: `impl` `Wrapper<T>` declared as `impl<T> Wrapper<T> {`
- line 38: `fn` `f` declared as `pub fn f(self) -> i32 { 5 }`
- ... 4 additional entries omitted from this compact per-file report

Directive and attribute surface:
- line 1: `#![feature(arbitrary_self_types_pointers)]`
- line 2: `#![feature(arbitrary_self_types)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- line 45: `assert_eq!(Wrapper(A).f(), 1);`
- line 47: `assert_eq!(Wrapper(A).g(), 2);`
- line 49: `assert_eq!(Wrapper(A).h(), 3);`
- line 53: `assert_eq!(a_ptr.i(), 4);`
- line 55: `assert_eq!(Wrapper(B).f(), 9);`
- line 57: `assert_eq!(Wrapper(C).f(), 10);`
- line 59: `assert_eq!(Wrapper(C).g(), 11);`

## Dependencies
- No explicit `use` or `extern crate` dependency is declared; the file relies on local items, the Rust prelude, standard library defaults, compiler built-ins, or compiletest-provided context.
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/self` and contributes to the `self` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/self/arbitrary_self_types_unshadowing_ptrs.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `feature`, `Self`, `Receiver`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.

## Test and Build Signals
- Source size: 61 line(s); detected named item count: 22.
- Inline diagnostic expectations: 7 marker(s).
- Compiletest directives: none visible; default UI behavior applies.
- Attributes/features: #![feature(arbitrary_self_types_pointers)]; #![feature(arbitrary_self_types)]
- Representative diagnostics: line 46: `//~^ ERROR: multiple applicable items in scope` | line 48: `//~^ ERROR: multiple applicable items in scope` | line 50: `//~^ ERROR: multiple applicable items in scope` | line 54: `//~^ ERROR: multiple applicable items in scope` | line 56: `//~^ ERROR: multiple applicable items in scope`
- Source comments that document intent: line 6: `// The receiver of the potentially shadowed method` | line 7: `// precisely matches that of the shadower` | line 15: `// The receiver of the potentially shadowed method is a reference` | line 22: `// The receiver of the potentially shadowed method is a mut reference`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
