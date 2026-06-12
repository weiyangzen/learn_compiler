# Research: sources/rust/tests/ui/self/self-vs-path-ambiguity.rs

## Purpose
`self-vs-path-ambiguity.rs` is a Rust compiler UI test for explicit self and method receiver validation. Rust UI coverage for explicit `self`, `Self`, receiver typing, arbitrary self types, object dispatch, and lifetime elision around method receivers. Its visible test surface includes struct `S`, impl `S`, fn `f`, fn `g`, fn `h`, fn `i`. It is driven by default compiletest behavior, and its inline markers indicate a compile-fail or diagnostic-shape signal with 1 diagnostic expectation(s).

## Important APIs and Data Structures
- line 3: `struct` `S` declared as `struct S;`
- line 5: `impl` `S` declared as `impl S {`
- line 6: `fn` `f` declared as `fn f(self::S: S) {}`
- line 7: `fn` `g` declared as `fn g(&self::S: &S) {}`
- line 8: `fn` `h` declared as `fn h(&mut self::S: &mut S) {}`
- line 9: `fn` `i` declared as `fn i(&'a self::S: &S) {} //~ ERROR unexpected lifetime `'a` in pattern`
- line 12: `fn` `main` declared as `fn main() {}`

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
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/self/self-vs-path-ambiguity.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `lifetime`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.

## Test and Build Signals
- Source size: 12 line(s); detected named item count: 7.
- Inline diagnostic expectations: 1 marker(s).
- Compiletest directives: none visible; default UI behavior applies.
- Representative diagnostics: line 9: `//~ ERROR unexpected lifetime `'a` in pattern`
- Source comments that document intent: line 1: `// Check that `self::foo` is parsed as a general pattern and not a self argument.`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
