# Research: sources/rust/tests/ui/sized-hierarchy/trait-alias-elaboration.rs

## Purpose
`trait-alias-elaboration.rs` is a Rust compiler UI test for sized hierarchy and pointee-sized bound validation. Rust UI coverage for the `Sized`/`PointeeSized` hierarchy, default bounds, trait alias elaboration, pretty-printing, and dyn rejection cases. Its visible test surface includes trait `Qux`, type `Foo`, type `Bar`, fn `main`. It is driven by default compiletest behavior, and its inline markers indicate a compile-fail or diagnostic-shape signal with 1 diagnostic expectation(s).

## Important APIs and Data Structures
- line 9: `trait` `Qux` declared as `trait Qux = Clone;`
- line 11: `type` `Foo` declared as `type Foo = dyn Qux + MetaSized;`
- line 14: `type` `Bar` declared as `type Bar = dyn Qux;`
- line 16: `fn` `main` declared as `fn main() {}`

Directive and attribute surface:
- line 1: `#![feature(sized_hierarchy, trait_alias)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- line 2: `use std::marker::MetaSized`
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/sized-hierarchy` and contributes to the `sized-hierarchy` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/sized-hierarchy/trait-alias-elaboration.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `feature`, `dyn`, `Sized`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.

## Test and Build Signals
- Source size: 16 line(s); detected named item count: 4.
- Inline diagnostic expectations: 1 marker(s).
- Compiletest directives: none visible; default UI behavior applies.
- Attributes/features: #![feature(sized_hierarchy, trait_alias)]
- Representative diagnostics: line 12: `//~^ ERROR: only auto traits can be used as additional traits in a trait object`
- Source comments that document intent: line 4: `// Trait aliases also have implicit `MetaSized` bounds, like traits. These are filtered out during` | line 5: `// elaboration of trait aliases when lowering `dyn TraitAlias` - however, if the user explicitly` | line 6: `// wrote `MetaSized` in the `dyn Trait` then that should still be an error so as not to accidentally` | line 7: `// accept this going forwards.`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
