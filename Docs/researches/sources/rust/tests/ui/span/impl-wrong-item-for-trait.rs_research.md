# Research: sources/rust/tests/ui/span/impl-wrong-item-for-trait.rs

## Purpose
`impl-wrong-item-for-trait.rs` is a Rust compiler UI test for diagnostic span regression validation. Rust UI coverage for diagnostic span quality across borrow checking, drop checking, trait impl errors, feature gates, imports, and error codes. Its visible test surface includes trait `Foo`, fn `bar`, const `MY_CONST`, struct `FooConstForMethod`, impl `Foo for FooConstForMethod`, const `bar`. It is driven by default compiletest behavior, and its inline markers indicate a compile-fail or diagnostic-shape signal with 7 diagnostic expectation(s).

## Important APIs and Data Structures
- line 3: `trait` `Foo` declared as `trait Foo {`
- line 4: `fn` `bar` declared as `fn bar(&self);`
- line 5: `const` `MY_CONST` declared as `const MY_CONST: u32;`
- line 8: `struct` `FooConstForMethod` declared as `pub struct FooConstForMethod;`
- line 10: `impl` `Foo for FooConstForMethod` declared as `impl Foo for FooConstForMethod {`
- line 12: `const` `bar` declared as `const bar: u64 = 1;`
- line 14: `const` `MY_CONST` declared as `const MY_CONST: u32 = 1;`
- line 17: `struct` `FooMethodForConst` declared as `pub struct FooMethodForConst;`
- line 19: `impl` `Foo for FooMethodForConst` declared as `impl Foo for FooMethodForConst {`
- line 21: `fn` `bar` declared as `fn bar(&self) {}`
- line 22: `fn` `MY_CONST` declared as `fn MY_CONST() {}`
- line 26: `struct` `FooTypeForMethod` declared as `pub struct FooTypeForMethod;`
- line 28: `impl` `Foo for FooTypeForMethod` declared as `impl Foo for FooTypeForMethod {`
- line 30: `type` `bar` declared as `type bar = u64;`
- line 32: `const` `MY_CONST` declared as `const MY_CONST: u32 = 1;`
- line 35: `impl` `Debug for FooTypeForMethod` declared as `impl Debug for FooTypeForMethod {}`
- line 38: `fn` `main` declared as `fn main() {}`

Directive and attribute surface:
- No compiletest directives or Rust attributes were detected in this source file.

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- line 1: `use std::fmt::Debug`
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/span` and contributes to the `span` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/span/impl-wrong-item-for-trait.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: no special high-risk keyword cluster beyond normal Rust UI-test syntax.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.
- Span-focused tests are sensitive to parser, HIR lowering, MIR borrow-check, and suggestion-label movement.

## Test and Build Signals
- Source size: 38 line(s); detected named item count: 17.
- Inline diagnostic expectations: 7 marker(s).
- Compiletest directives: none visible; default UI behavior applies.
- Representative diagnostics: line 11: `//~^ ERROR E0046` | line 13: `//~^ ERROR E0323` | line 20: `//~^ ERROR E0046` | line 23: `//~^ ERROR E0324` | line 29: `//~^ ERROR E0046`
- Source comments that document intent: line 11: `//~^ ERROR E0046` | line 13: `//~^ ERROR E0323` | line 20: `//~^ ERROR E0046` | line 23: `//~^ ERROR E0324`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
