# Research: sources/rust/tests/ui/self/self-impl.rs

## Purpose
`self-impl.rs` is a Rust compiler UI test for explicit self and method receiver validation. Rust UI coverage for explicit `self`, `Self`, receiver typing, arbitrary self types, object dispatch, and lifetime elision around method receivers. Its visible test surface includes struct `Bar`, trait `Foo`, type `Baz`, trait `SuperFoo`, type `SuperBaz`, impl `Foo for Bar`. It is driven by default compiletest behavior, and its inline markers indicate a compile-fail or diagnostic-shape signal with 2 diagnostic expectation(s).

## Important APIs and Data Structures
- line 3: `struct` `Bar` declared as `struct Bar;`
- line 5: `trait` `Foo` declared as `trait Foo {`
- line 6: `type` `Baz` declared as `type Baz;`
- line 9: `trait` `SuperFoo` declared as `trait SuperFoo {`
- line 10: `type` `SuperBaz` declared as `type SuperBaz;`
- line 13: `impl` `Foo for Bar` declared as `impl Foo for Bar {`
- line 14: `type` `Baz` declared as `type Baz = bool;`
- line 17: `impl` `SuperFoo for Bar` declared as `impl SuperFoo for Bar {`
- line 18: `type` `SuperBaz` declared as `type SuperBaz = bool;`
- line 21: `impl` `Bar` declared as `impl Bar {`
- line 22: `fn` `f` declared as `fn f() {`
- line 30: `fn` `main` declared as `fn main() {}`

Directive and attribute surface:
- No compiletest directives or Rust attributes were detected in this source file.

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- No explicit `use` or `extern crate` dependency is declared; the file relies on local items, the Rust prelude, standard library defaults, compiler built-ins, or compiletest-provided context.
- Most dependencies are implicit rustc front-end rules, compiletest harness behavior, and the standard prelude.

## Integration Points
- The file lives in `sources/rust/tests/ui/self` and contributes to the `self` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/self/self-impl.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `Self`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.

## Test and Build Signals
- Source size: 30 line(s); detected named item count: 12.
- Inline diagnostic expectations: 2 marker(s).
- Compiletest directives: none visible; default UI behavior applies.
- Representative diagnostics: line 24: `//~^ ERROR ambiguous associated type` | line 26: `//~^ ERROR ambiguous associated type`
- Source comments that document intent: line 1: `// Test that unsupported uses of `Self` in impls don't crash` | line 24: `//~^ ERROR ambiguous associated type` | line 26: `//~^ ERROR ambiguous associated type`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
