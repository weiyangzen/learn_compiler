# Research: sources/rust/tests/ui/self/explicit-self.rs

## Purpose
`explicit-self.rs` is a Rust compiler UI test for explicit self and method receiver validation. Rust UI coverage for explicit `self`, `Self`, receiver typing, arbitrary self types, object dispatch, and lifetime elision around method receivers. Its visible test surface includes static `tau`, struct `Point`, struct `Size`, enum `shape`, fn `compute_area`, impl `shape`. It is driven by //@ run-pass, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 6: `static` `tau` declared as `static tau: f64 = 2.0*3.14159265358979323;`
- line 8: `struct` `Point` declared as `struct Point {x: f64, y: f64}`
- line 9: `struct` `Size` declared as `struct Size {w: f64, h: f64}`
- line 10: `enum` `shape` declared as `enum shape {`
- line 16: `fn` `compute_area` declared as `fn compute_area(shape: &shape) -> f64 {`
- line 23: `impl` `shape` declared as `impl shape {`
- line 25: `fn` `select` declared as `pub fn select<'r, T>(&self, threshold: f64, a: &'r T, b: &'r T)`
- line 31: `fn` `select_based_on_unit_circle` declared as `fn select_based_on_unit_circle<'r, T>(`
- line 39: `struct` `thing` declared as `struct thing {`
- line 44: `struct` `A` declared as `struct A {`
- line 48: `fn` `thing` declared as `fn thing(x: A) -> thing {`
- line 54: `impl` `thing` declared as `impl thing {`
- line 55: `fn` `bar` declared as `pub fn bar(self: Box<thing>) -> isize { self.x.a }`
- line 56: `fn` `quux` declared as `pub fn quux(&self) -> isize { self.x.a }`
- line 57: `fn` `baz` declared as `pub fn baz<'a>(&'a self) -> &'a A { &self.x }`
- line 58: `fn` `spam` declared as `pub fn spam(self) -> isize { self.x.a }`
- line 61: `trait` `Nus` declared as `trait Nus { fn f(&self); }`
- line 62: `impl` `Nus for thing` declared as `impl Nus for thing { fn f(&self) {} }`
- ... 1 additional entries omitted from this compact per-file report

Directive and attribute surface:
- line 1: `//@ run-pass`
- line 2: `#![allow(dead_code)]`
- line 3: `#![allow(non_camel_case_types)]`
- line 4: `#![allow(non_upper_case_globals)]`
- line 38: `#[derive(Clone)]`
- line 43: `#[derive(Clone)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- line 35: `shape.select(threshold, a, b)`
- line 66: `assert_eq!(y.clone().bar(), 10);`
- line 67: `assert_eq!(y.quux(), 10);`
- line 70: `assert_eq!(z.spam(), 11);`

## Dependencies
- No explicit `use` or `extern crate` dependency is declared; the file relies on local items, the Rust prelude, standard library defaults, compiler built-ins, or compiletest-provided context.
- Most dependencies are implicit rustc front-end rules, compiletest harness behavior, and the standard prelude.

## Integration Points
- The file lives in `sources/rust/tests/ui/self` and contributes to the `self` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/self/explicit-self.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.

## Risks
- Risk-sensitive constructs visible in the source: no special high-risk keyword cluster beyond normal Rust UI-test syntax.

## Test and Build Signals
- Source size: 71 line(s); detected named item count: 19.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ run-pass
- Attributes/features: #![allow(dead_code)]; #![allow(non_camel_case_types)]; #![allow(non_upper_case_globals)]; #[derive(Clone)]; #[derive(Clone)]
- Source comments that document intent: line 24: `// self is in the implicit self region`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
