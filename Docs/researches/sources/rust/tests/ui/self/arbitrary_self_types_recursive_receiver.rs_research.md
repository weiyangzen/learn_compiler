# Research: sources/rust/tests/ui/self/arbitrary_self_types_recursive_receiver.rs

## Purpose
`arbitrary_self_types_recursive_receiver.rs` is a Rust compiler UI test for arbitrary self type receiver validation. Rust UI coverage for explicit `self`, `Self`, receiver typing, arbitrary self types, object dispatch, and lifetime elision around method receivers. Its visible test surface includes struct `MyNonNull`, impl `std::ops::Receiver for MyNonNull<T>`, type `Target`, impl `MyNonNull<T>`, fn `foo`, fn `cast`. It is driven by //@ run-pass, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 20: `struct` `MyNonNull` declared as `struct MyNonNull<T>(*const T);`
- line 22: `impl` `std::ops::Receiver for MyNonNull<T>` declared as `impl<T> std::ops::Receiver for MyNonNull<T> {`
- line 23: `type` `Target` declared as `type Target = T;`
- line 27: `impl` `MyNonNull<T>` declared as `impl<T> MyNonNull<T> {`
- line 28: `fn` `foo` declared as `fn foo<U>(&self) -> *const U {`
- line 37: `fn` `cast` declared as `fn cast<U>(&self) -> MyNonNull<U> {`
- line 40: `fn` `bar` declared as `fn bar(&self) -> *const T {`
- line 46: `struct` `Foo` declared as `struct Foo(usize);`
- line 48: `struct` `Bar` declared as `struct Bar(usize);`
- line 50: `fn` `main` declared as `fn main() {`

Directive and attribute surface:
- line 1: `//@ run-pass`
- line 2: `#![feature(arbitrary_self_types)]`
- line 26: `#[allow(dead_code)]`
- line 45: `#[repr(transparent)]`
- line 47: `#[repr(transparent)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- line 29: `let mnn = self.cast::<U>();`
- line 35: `mnn.bar()`
- line 37: `fn cast<U>(&self) -> MyNonNull<U> {`
- line 53: `let _bar_ptr: *const Bar = ptr.foo();`

## Dependencies
- No explicit `use` or `extern crate` dependency is declared; the file relies on local items, the Rust prelude, standard library defaults, compiler built-ins, or compiletest-provided context.
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/self` and contributes to the `self` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/self/arbitrary_self_types_recursive_receiver.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.

## Risks
- Risk-sensitive constructs visible in the source: `feature`, `Deref`, `Receiver`.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.

## Test and Build Signals
- Source size: 54 line(s); detected named item count: 10.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ run-pass
- Attributes/features: #![feature(arbitrary_self_types)]; #[allow(dead_code)]; #[repr(transparent)]; #[repr(transparent)]
- Source comments that document intent: line 4: `// When probing for methods, we step forward through a chain of types. The first` | line 5: `// few of those steps can be reached by jumping through the chain of Derefs or the` | line 6: `// chain of Receivers. Later steps can only be reached by following the chain of` | line 7: `// Receivers. For instance, supposing A and B implement both Receiver and Deref,`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
