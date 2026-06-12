# Research: sources/rust/tests/ui/self/invalid-self-dyn-receiver.rs

## Purpose
`invalid-self-dyn-receiver.rs` is a Rust compiler UI test for explicit self and method receiver validation. Rust UI coverage for explicit `self`, `Self`, receiver typing, arbitrary self types, object dispatch, and lifetime elision around method receivers. Its visible test surface includes trait `Foo`, fn `method`, trait `Bar`, fn `test`, fn `main`. It is driven by default compiletest behavior, and its inline markers indicate a compile-fail or diagnostic-shape signal with 1 diagnostic expectation(s).

## Important APIs and Data Structures
- line 9: `trait` `Foo` declared as `trait Foo: Deref<Target = dyn Bar> {`
- line 10: `fn` `method` declared as `fn method(self: &dyn Bar) {}`
- line 14: `trait` `Bar` declared as `trait Bar {}`
- line 16: `fn` `test` declared as `fn test(x: &dyn Foo) {`
- line 20: `fn` `main` declared as `fn main() {}`

Directive and attribute surface:
- line 5: `#![feature(arbitrary_self_types)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- line 17: `x.method();`

## Dependencies
- line 7: `use std::ops::Deref`
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/self` and contributes to the `self` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/self/invalid-self-dyn-receiver.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `feature`, `dyn`, `Deref`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.

## Test and Build Signals
- Source size: 20 line(s); detected named item count: 5.
- Inline diagnostic expectations: 1 marker(s).
- Compiletest directives: none visible; default UI behavior applies.
- Attributes/features: #![feature(arbitrary_self_types)]
- Representative diagnostics: line 11: `//~^ ERROR invalid `self` parameter type: `&dyn Bar``
- Source comments that document intent: line 1: `// Makes sure we don't ICE when encountering a receiver that is *ostensibly* dyn safe,` | line 2: `// because it satisfies `&dyn Bar: DispatchFromDyn<&dyn Bar>`, but is not a valid receiver` | line 3: `// in wfcheck.` | line 11: `//~^ ERROR invalid `self` parameter type: `&dyn Bar``

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
