# Research: sources/rust/tests/ui/single-use-lifetime/zero-uses-in-fn.rs

## Purpose
`zero-uses-in-fn.rs` is a Rust compiler UI test for single-use lifetime lint validation. Rust UI coverage for the single-use lifetime lint across functions, impls, traits, derives, impl Trait, and lifetime-use counting. Its visible test surface includes fn `september`, fn `october`, fn `november`, fn `main`. It is driven by //@ run-rustfix, and its inline markers indicate a compile-fail or diagnostic-shape signal with 6 diagnostic expectation(s).

## Important APIs and Data Structures
- line 8: `fn` `september` declared as `fn september<'a>() {}`
- line 12: `fn` `october` declared as `fn october<'a, 'b, T>(s: &'b T) -> &'b T {`
- line 18: `fn` `november` declared as `fn november<'a, 'b>(s: &'a str) -> &'a str {`
- line 24: `fn` `main` declared as `fn main() {}`

Directive and attribute surface:
- line 1: `//@ run-rustfix`
- line 5: `#![deny(unused_lifetimes)]`
- line 6: `#![allow(dead_code, unused_variables)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- No explicit `use` or `extern crate` dependency is declared; the file relies on local items, the Rust prelude, standard library defaults, compiler built-ins, or compiletest-provided context.
- Most dependencies are implicit rustc front-end rules, compiletest harness behavior, and the standard prelude.

## Integration Points
- The file lives in `sources/rust/tests/ui/single-use-lifetime` and contributes to the `single-use-lifetime` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/single-use-lifetime/zero-uses-in-fn.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `lifetime`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.

## Test and Build Signals
- Source size: 24 line(s); detected named item count: 4.
- Inline diagnostic expectations: 6 marker(s).
- Compiletest directives: //@ run-rustfix
- Attributes/features: #![deny(unused_lifetimes)]; #![allow(dead_code, unused_variables)]
- Representative diagnostics: line 9: `//~^ ERROR lifetime parameter `'a` never used` | line 10: `//~| HELP elide the unused lifetime` | line 13: `//~^ ERROR lifetime parameter `'a` never used` | line 14: `//~| HELP elide the unused lifetime` | line 19: `//~^ ERROR lifetime parameter `'b` never used`
- Source comments that document intent: line 3: `// Test that we DO warn when lifetime name is not used at all.` | line 9: `//~^ ERROR lifetime parameter `'a` never used` | line 10: `//~| HELP elide the unused lifetime` | line 13: `//~^ ERROR lifetime parameter `'a` never used`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
