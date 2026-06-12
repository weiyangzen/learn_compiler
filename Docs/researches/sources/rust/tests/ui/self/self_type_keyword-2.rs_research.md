# Research: sources/rust/tests/ui/self/self_type_keyword-2.rs

## Purpose
`self_type_keyword-2.rs` is a Rust compiler UI test for explicit self and method receiver validation. Rust UI coverage for explicit `self`, `Self`, receiver typing, arbitrary self types, object dispatch, and lifetime elision around method receivers. Its visible test surface includes fn `main`. It is driven by default compiletest behavior, and its inline markers indicate a compile-fail or diagnostic-shape signal with 4 diagnostic expectation(s).

## Important APIs and Data Structures
- line 3: `fn` `main` declared as `pub fn main() {`

Directive and attribute surface:
- No compiletest directives or Rust attributes were detected in this source file.

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- line 1: `use self::Self as Foo; //~ ERROR unresolved import `self::Self``
- Most dependencies are implicit rustc front-end rules, compiletest harness behavior, and the standard prelude.

## Integration Points
- The file lives in `sources/rust/tests/ui/self` and contributes to the `self` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/self/self_type_keyword-2.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `Self`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.

## Test and Build Signals
- Source size: 13 line(s); detected named item count: 1.
- Inline diagnostic expectations: 4 marker(s).
- Compiletest directives: none visible; default UI behavior applies.
- Representative diagnostics: line 1: `//~ ERROR unresolved import `self::Self`` | line 5: `//~^ ERROR cannot find unit struct, unit variant or constant `Self` in this scope` | line 9: `//~^ ERROR cannot find unit struct, unit variant or constant `Self` in this scope` | line 11: `//~^ ERROR cannot find unit struct, unit variant or constant `Self` in this scope`
- Source comments that document intent: line 5: `//~^ ERROR cannot find unit struct, unit variant or constant `Self` in this scope` | line 9: `//~^ ERROR cannot find unit struct, unit variant or constant `Self` in this scope` | line 11: `//~^ ERROR cannot find unit struct, unit variant or constant `Self` in this scope`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
