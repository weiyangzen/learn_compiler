# Research: sources/rust/tests/ui/self/arbitrary_self_types_shadowing_val_constptr.rs

## Purpose
`arbitrary_self_types_shadowing_val_constptr.rs` is a Rust compiler UI test for arbitrary self type receiver validation. Rust UI coverage for explicit `self`, `Self`, receiver typing, arbitrary self types, object dispatch, and lifetime elision around method receivers. Its visible test surface includes struct `A`, impl `A`, fn `f`, struct `MyNonNull`, impl `core::ops::Receiver for MyNonNull<T>`, type `Target`. It is driven by //@ run-pass, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 6: `struct` `A` declared as `pub struct A;`
- line 8: `impl` `A` declared as `impl A {`
- line 9: `fn` `f` declared as `pub fn f(self: *const MyNonNull<Self>) -> i32 { 1 }`
- line 12: `struct` `MyNonNull` declared as `pub struct MyNonNull<T>(T);`
- line 14: `impl` `core::ops::Receiver for MyNonNull<T>` declared as `impl<T> core::ops::Receiver for MyNonNull<T> {`
- line 15: `type` `Target` declared as `type Target = T;`
- line 18: `impl` `MyNonNull<T>` declared as `impl<T> MyNonNull<T> {`
- line 21: `fn` `f` declared as `pub fn f(self: *mut Self) -> i32 {`
- line 26: `fn` `main` declared as `fn main() {`

Directive and attribute surface:
- line 1: `//@ run-pass`
- line 3: `#![feature(arbitrary_self_types)]`
- line 4: `#![feature(arbitrary_self_types_pointers)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- line 32: `assert_eq!(b.f(), 2);`

## Dependencies
- No explicit `use` or `extern crate` dependency is declared; the file relies on local items, the Rust prelude, standard library defaults, compiler built-ins, or compiletest-provided context.
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/self` and contributes to the `self` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/self/arbitrary_self_types_shadowing_val_constptr.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.

## Risks
- Risk-sensitive constructs visible in the source: `feature`, `Self`, `Receiver`.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.

## Test and Build Signals
- Source size: 33 line(s); detected named item count: 9.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ run-pass
- Attributes/features: #![feature(arbitrary_self_types)]; #![feature(arbitrary_self_types_pointers)]
- Source comments that document intent: line 19: `// Imagine this a NEW method in B<T> shadowing an EXISTING` | line 20: `// method in A.` | line 30: `// We actually allow the shadowing in the case of const vs mut raw` | line 31: `// pointer receivers.`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
