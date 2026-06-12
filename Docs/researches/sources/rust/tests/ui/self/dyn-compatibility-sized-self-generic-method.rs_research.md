# Research: sources/rust/tests/ui/self/dyn-compatibility-sized-self-generic-method.rs

## Purpose
`dyn-compatibility-sized-self-generic-method.rs` is a Rust compiler UI test for dyn compatibility and dispatch receiver validation. Rust UI coverage for explicit `self`, `Self`, receiver typing, arbitrary self types, object dispatch, and lifetime elision around method receivers. Its visible test surface includes trait `Counter`, fn `tick`, fn `with`, struct `CCounter`, impl `Counter for CCounter`, fn `tick`. It is driven by //@ run-pass, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 7: `trait` `Counter` declared as `trait Counter {`
- line 8: `fn` `tick` declared as `fn tick(&mut self) -> u32;`
- line 9: `fn` `with` declared as `fn with<F:FnOnce(u32)>(&self, f: F) where Self : Sized;`
- line 12: `struct` `CCounter` declared as `struct CCounter {`
- line 16: `impl` `Counter for CCounter` declared as `impl Counter for CCounter {`
- line 17: `fn` `tick` declared as `fn tick(&mut self) -> u32 { self.c += 1; self.c }`
- line 18: `fn` `with` declared as `fn with<F:FnOnce(u32)>(&self, f: F) { f(self.c); }`
- line 21: `fn` `tick1` declared as `fn tick1<C:Counter>(c: &mut C) {`
- line 26: `fn` `tick2` declared as `fn tick2(c: &mut dyn Counter) {`
- line 30: `fn` `tick3` declared as `fn tick3<C:?Sized+Counter>(c: &mut C) {`
- line 35: `fn` `main` declared as `fn main() {`

Directive and attribute surface:
- line 1: `//@ run-pass`
- line 2: `#![allow(unused_variables)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- line 23: `c.with(|i| ());`
- line 31: `c.tick();`
- line 32: `c.tick();`
- line 38: `assert_eq!(c.tick(), 3);`

## Dependencies
- No explicit `use` or `extern crate` dependency is declared; the file relies on local items, the Rust prelude, standard library defaults, compiler built-ins, or compiletest-provided context.
- Most dependencies are implicit rustc front-end rules, compiletest harness behavior, and the standard prelude.

## Integration Points
- The file lives in `sources/rust/tests/ui/self` and contributes to the `self` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/self/dyn-compatibility-sized-self-generic-method.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.

## Risks
- Risk-sensitive constructs visible in the source: `dyn`, `Self`, `Sized`.

## Test and Build Signals
- Source size: 39 line(s); detected named item count: 11.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ run-pass
- Attributes/features: #![allow(unused_variables)]
- Source comments that document intent: line 3: `// Check that a trait is still dyn-compatible (and usable) if it has` | line 4: `// generic methods so long as they require `Self : Sized`.`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
