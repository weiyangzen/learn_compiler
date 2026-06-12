# Research: sources/rust/tests/ui/sized-hierarchy/pretty-print-no-feat-dep-has-feat.rs

## Purpose
`pretty-print-no-feat-dep-has-feat.rs` is a Rust compiler UI test for sized hierarchy and pointee-sized bound validation. Rust UI coverage for the `Sized`/`PointeeSized` hierarchy, default bounds, trait alias elaboration, pretty-printing, and dyn rejection cases. Its visible test surface includes struct `X`, impl `SizedTr for X<T>`, impl `NegSizedTr for X<T>`, impl `MetaSizedTr for X<T>`, impl `PointeeSizedTr for X<T>`. It is driven by //@ aux-build:pretty-print-dep.rs, //@ compile-flags: --crate-type=lib, and its inline markers indicate a compile-fail or diagnostic-shape signal with 4 diagnostic expectation(s).

## Important APIs and Data Structures
- line 14: `struct` `X` declared as `struct X<T>(T);`
- line 16: `impl` `SizedTr for X<T>` declared as `impl<T: Sized> SizedTr for X<T> {}`
- line 19: `impl` `NegSizedTr for X<T>` declared as `impl<T: ?Sized> NegSizedTr for X<T> {}`
- line 22: `impl` `MetaSizedTr for X<T>` declared as `impl<T: ?Sized> MetaSizedTr for X<T> {}`
- line 25: `impl` `PointeeSizedTr for X<T>` declared as `impl<T: ?Sized> PointeeSizedTr for X<T> {}`

Directive and attribute surface:
- line 1: `//@ aux-build:pretty-print-dep.rs`
- line 2: `//@ compile-flags: --crate-type=lib`

## Control Flow
The file is declaration-centered. Compiletest applies directives, rustc processes item definitions and obligations, and the result is determined by successful type checking or by matching the annotated diagnostics rather than by a long runtime path.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- line 4: `extern crate pretty_print_dep`
- line 5: `use pretty_print_dep::{SizedTr, NegSizedTr, MetaSizedTr, PointeeSizedTr}`
- `aux-build` directives make sibling auxiliary crates part of the build contract.
- Compile flags are semantic inputs and may control target features, crate type, optimization, edition, or diagnostic modes.

## Integration Points
- The file lives in `sources/rust/tests/ui/sized-hierarchy` and contributes to the `sized-hierarchy` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/sized-hierarchy/pretty-print-no-feat-dep-has-feat.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.
- Dependent tests must compile the auxiliary crate first and link or import it with the crate name expected by the source.

## Risks
- Risk-sensitive constructs visible in the source: `Sized`, `extern`, `PointeeSized`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.

## Test and Build Signals
- Source size: 26 line(s); detected named item count: 5.
- Inline diagnostic expectations: 4 marker(s).
- Compiletest directives: //@ aux-build:pretty-print-dep.rs; //@ compile-flags: --crate-type=lib
- Representative diagnostics: line 17: `//~^ ERROR conflicting implementations of trait `SizedTr` for type `X<_>`` | line 20: `//~^ ERROR conflicting implementations of trait `NegSizedTr` for type `X<_>`` | line 23: `//~^ ERROR conflicting implementations of trait `MetaSizedTr` for type `X<_>`` | line 26: `//~^ ERROR conflicting implementations of trait `PointeeSizedTr` for type `X<_>``
- Source comments that document intent: line 7: `// Test that printing the sizedness trait bounds in the conflicting impl error without enabling` | line 8: `// `sized_hierarchy` will continue to print `?Sized`, even if the dependency is compiled with` | line 9: `// `sized_hierarchy`.` | line 11: `// It isn't possible to write a test that matches the multiline note containing the important`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
