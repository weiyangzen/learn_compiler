# Research: sources/rust/tests/ui/sized-hierarchy/pretty-print-opaque-no-feat.rs

## Purpose
`pretty-print-opaque-no-feat.rs` is a Rust compiler UI test for sized hierarchy and pointee-sized bound validation. Rust UI coverage for the `Sized`/`PointeeSized` hierarchy, default bounds, trait alias elaboration, pretty-printing, and dyn rejection cases. Its visible test surface includes trait `Tr`, impl `Tr for u32`, fn `foo`. It is driven by //@ compile-flags: --crate-type=lib, and its inline markers indicate a compile-fail or diagnostic-shape signal with 1 diagnostic expectation(s).

## Important APIs and Data Structures
- line 3: `trait` `Tr` declared as `pub trait Tr {}`
- line 4: `impl` `Tr for u32` declared as `impl Tr for u32 {}`
- line 6: `fn` `foo` declared as `pub fn foo() -> Box<impl Tr + ?Sized> {`

Directive and attribute surface:
- line 1: `//@ compile-flags: --crate-type=lib`

## Control Flow
The file is declaration-centered. Compiletest applies directives, rustc processes item definitions and obligations, and the result is determined by successful type checking or by matching the annotated diagnostics rather than by a long runtime path.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- No explicit `use` or `extern crate` dependency is declared; the file relies on local items, the Rust prelude, standard library defaults, compiler built-ins, or compiletest-provided context.
- Compile flags are semantic inputs and may control target features, crate type, optimization, edition, or diagnostic modes.

## Integration Points
- The file lives in `sources/rust/tests/ui/sized-hierarchy` and contributes to the `sized-hierarchy` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/sized-hierarchy/pretty-print-opaque-no-feat.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `dyn`, `Sized`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.

## Test and Build Signals
- Source size: 13 line(s); detected named item count: 3.
- Inline diagnostic expectations: 1 marker(s).
- Compiletest directives: //@ compile-flags: --crate-type=lib
- Representative diagnostics: line 10: `//~^ ERROR: the size for values of type `impl Tr + ?Sized` cannot be known`
- Source comments that document intent: line 10: `//~^ ERROR: the size for values of type `impl Tr + ?Sized` cannot be known`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
