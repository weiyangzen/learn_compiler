# Research: sources/rust/tests/ui/sized-hierarchy/pointee-validation.rs

## Purpose
`pointee-validation.rs` is a Rust compiler UI test for sized hierarchy and pointee-sized bound validation. Rust UI coverage for the `Sized`/`PointeeSized` hierarchy, default bounds, trait alias elaboration, pretty-printing, and dyn rejection cases. Its visible test surface includes struct `T`, const `fn`, fn `main`. It is driven by default compiletest behavior, and its inline markers indicate a compile-fail or diagnostic-shape signal with 8 diagnostic expectation(s).

## Important APIs and Data Structures
- line 8: `struct` `T` declared as `struct T where (): PointeeSized<(), Undefined = ()>;`
- line 12: `const` `fn` declared as `const fn test<T, U>() where T: const PointeeSized, U: [const] PointeeSized {}`
- line 20: `fn` `main` declared as `fn main() {}`

Directive and attribute surface:
- line 4: `#![feature(sized_hierarchy)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- line 6: `use std::marker::PointeeSized`
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/sized-hierarchy` and contributes to the `sized-hierarchy` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/sized-hierarchy/pointee-validation.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `feature`, `Sized`, `drop`, `PointeeSized`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.

## Test and Build Signals
- Source size: 20 line(s); detected named item count: 3.
- Inline diagnostic expectations: 8 marker(s).
- Compiletest directives: none visible; default UI behavior applies.
- Attributes/features: #![feature(sized_hierarchy)]
- Representative diagnostics: line 9: `//~^ ERROR trait takes 0 generic arguments but 1 generic argument was supplied` | line 10: `//~| ERROR associated type `Undefined` not found for `PointeeSized`` | line 13: `//~^ ERROR `const` can only be applied to `const` traits` | line 14: `//~| ERROR `const` can only be applied to `const` traits` | line 15: `//~| ERROR const trait impls are experimental`
- Source comments that document intent: line 1: `// Test that despite us dropping `PointeeSized` bounds during HIR ty lowering` | line 2: `// we still validate it first.` | line 3: `// issue: <https://github.com/rust-lang/rust/issues/142718>` | line 9: `//~^ ERROR trait takes 0 generic arguments but 1 generic argument was supplied`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
