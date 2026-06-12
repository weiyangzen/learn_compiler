# Research: sources/rust/tests/ui/self/self-infer.rs

## Purpose
`self-infer.rs` is a Rust compiler UI test for explicit self and method receiver validation. Rust UI coverage for explicit `self`, `Self`, receiver typing, arbitrary self types, object dispatch, and lifetime elision around method receivers. Its visible test surface includes struct `S`, impl `S`, fn `f`, fn `g`, fn `main`. It is driven by default compiletest behavior, and its inline markers indicate a compile-fail or diagnostic-shape signal with 2 diagnostic expectation(s).

## Important APIs and Data Structures
- line 1: `struct` `S` declared as `struct S;`
- line 3: `impl` `S` declared as `impl S {`
- line 4: `fn` `f` declared as `fn f(self: _) {} //~ERROR the placeholder `_` is not allowed within types on item signatures for methods`
- line 5: `fn` `g` declared as `fn g(self: &_) {} //~ERROR the placeholder `_` is not allowed within types on item signatures for methods`
- line 8: `fn` `main` declared as `fn main() {}`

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
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/self/self-infer.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: no special high-risk keyword cluster beyond normal Rust UI-test syntax.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.

## Test and Build Signals
- Source size: 8 line(s); detected named item count: 5.
- Inline diagnostic expectations: 2 marker(s).
- Compiletest directives: none visible; default UI behavior applies.
- Representative diagnostics: line 4: `//~ERROR the placeholder `_` is not allowed within types on item signatures for methods` | line 5: `//~ERROR the placeholder `_` is not allowed within types on item signatures for methods`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
