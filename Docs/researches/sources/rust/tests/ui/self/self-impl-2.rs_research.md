# Research: sources/rust/tests/ui/self/self-impl-2.rs

## Purpose
`self-impl-2.rs` is a Rust compiler UI test for explicit self and method receiver validation. Rust UI coverage for explicit `self`, `Self`, receiver typing, arbitrary self types, object dispatch, and lifetime elision around method receivers. Its visible test surface includes struct `Foo`, impl `Foo`, fn `foo`, fn `baz`, type `Foo`, fn `empty`. It is driven by //@ run-pass, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 7: `struct` `Foo` declared as `struct Foo;`
- line 10: `impl` `Foo` declared as `impl Foo {`
- line 11: `fn` `foo` declared as `fn foo(_x: Self, _y: &Self, _z: Box<Self>) -> Self {`
- line 15: `fn` `baz` declared as `fn baz() {`
- line 17: `type` `Foo` declared as `type Foo = i32;`
- line 24: `fn` `empty` declared as `fn empty() {}`
- line 28: `struct` `Baz` declared as `pub struct Baz<X> {`
- line 32: `trait` `SuperBar` declared as `trait SuperBar {`
- line 33: `type` `SuperQux` declared as `type SuperQux;`
- line 36: `trait` `Bar` declared as `trait Bar<X>: SuperBar {`
- line 37: `type` `Qux` declared as `type Qux;`
- line 39: `fn` `bar` declared as `fn bar(x: Self, y: &Self, z: Box<Self>, _: Self::SuperQux) -> Self;`
- line 40: `fn` `dummy` declared as `fn dummy(&self, x: X) { }`
- line 43: `impl` `SuperBar for Box<Baz<isize>>` declared as `impl SuperBar for Box<Baz<isize>> {`
- line 44: `type` `SuperQux` declared as `type SuperQux = bool;`
- line 47: `impl` `Bar<isize> for Box<Baz<isize>>` declared as `impl Bar<isize> for Box<Baz<isize>> {`
- line 48: `type` `Qux` declared as `type Qux = i32;`
- line 50: `fn` `bar` declared as `fn bar(_x: Self, _y: &Self, _z: Box<Self>, _: Self::SuperQux) -> Self {`
- ... 1 additional entries omitted from this compact per-file report

Directive and attribute surface:
- line 1: `//@ run-pass`
- line 2: `#![allow(dead_code)]`
- line 3: `#![allow(unused_variables)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- No explicit `use` or `extern crate` dependency is declared; the file relies on local items, the Rust prelude, standard library defaults, compiler built-ins, or compiletest-provided context.
- Most dependencies are implicit rustc front-end rules, compiletest harness behavior, and the standard prelude.

## Integration Points
- The file lives in `sources/rust/tests/ui/self` and contributes to the `self` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/self/self-impl-2.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.

## Risks
- Risk-sensitive constructs visible in the source: `Self`.

## Test and Build Signals
- Source size: 67 line(s); detected named item count: 19.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ run-pass
- Attributes/features: #![allow(dead_code)]; #![allow(unused_variables)]
- Source comments that document intent: line 4: `// Test that we can use `Self` types in impls in the expected way.` | line 9: `// Test uses on inherent impl.` | line 16: `// Test that Self cannot be shadowed.` | line 18: `// There is no empty method on i32.`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
