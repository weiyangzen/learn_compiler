# Research: sources/rust/tests/ui/self/self-ctor-nongeneric.rs

## Purpose
`self-ctor-nongeneric.rs` is a Rust compiler UI test for explicit self and method receiver validation. Rust UI coverage for explicit `self`, `Self`, receiver typing, arbitrary self types, object dispatch, and lifetime elision around method receivers. Its visible test surface includes struct `S0`, impl `S0`, fn `foo`, const `C`, fn `bar`, fn `main`. It is driven by //@ check-pass, and its inline markers indicate a compile-fail or diagnostic-shape signal with 4 diagnostic expectation(s).

## Important APIs and Data Structures
- line 4: `struct` `S0` declared as `struct S0(usize);`
- line 6: `impl` `S0` declared as `impl S0 {`
- line 7: `fn` `foo` declared as `fn foo() {`
- line 8: `const` `C` declared as `const C: S0 = Self(0);`
- line 11: `fn` `bar` declared as `fn bar() -> S0 {`
- line 19: `fn` `main` declared as `fn main() {}`

Directive and attribute surface:
- line 2: `//@ check-pass`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- No explicit `use` or `extern crate` dependency is declared; the file relies on local items, the Rust prelude, standard library defaults, compiler built-ins, or compiletest-provided context.
- Most dependencies are implicit rustc front-end rules, compiletest harness behavior, and the standard prelude.

## Integration Points
- The file lives in `sources/rust/tests/ui/self` and contributes to the `self` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/self/self-ctor-nongeneric.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `Self`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.

## Test and Build Signals
- Source size: 19 line(s); detected named item count: 6.
- Inline diagnostic expectations: 4 marker(s).
- Compiletest directives: //@ check-pass
- Representative diagnostics: line 9: `//~^ WARN can't reference `Self` constructor from outer item` | line 10: `//~| WARN this was previously accepted by the compiler but is being phased out` | line 13: `//~^ WARN can't reference `Self` constructor from outer item` | line 14: `//~| WARN this was previously accepted by the compiler but is being phased out`
- Source comments that document intent: line 1: `// `Self` as a constructor is currently allowed when the outer item is not generic.` | line 9: `//~^ WARN can't reference `Self` constructor from outer item` | line 10: `//~| WARN this was previously accepted by the compiler but is being phased out` | line 13: `//~^ WARN can't reference `Self` constructor from outer item`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
