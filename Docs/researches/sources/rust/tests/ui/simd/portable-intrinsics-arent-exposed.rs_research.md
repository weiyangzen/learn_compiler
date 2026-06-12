# Research: sources/rust/tests/ui/simd/portable-intrinsics-arent-exposed.rs

## Purpose
`portable-intrinsics-arent-exposed.rs` is a Rust compiler UI test for SIMD type, intrinsic, and layout validation. Rust UI coverage for SIMD representation, monomorphization, intrinsics, lane limits, masks, casts, target features, and vector layout rules. Its visible test surface includes fn `main`. It is driven by //@ edition:2015, and its inline markers indicate a compile-fail or diagnostic-shape signal with 2 diagnostic expectation(s).

## Important APIs and Data Structures
- line 8: `fn` `main` declared as `fn main() {`

Directive and attribute surface:
- line 1: `//@ edition:2015`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- line 5: `use core::simd::intrinsics; //~ERROR E0433`
- line 6: `use std::simd::intrinsics; //~ERROR E0432`
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/simd` and contributes to the `simd` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/simd/portable-intrinsics-arent-exposed.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `feature`, `simd`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.
- SIMD coverage is sensitive to vector lane rules, target support, ABI layout, and intrinsic signatures.

## Test and Build Signals
- Source size: 10 line(s); detected named item count: 1.
- Inline diagnostic expectations: 2 marker(s).
- Compiletest directives: //@ edition:2015
- Representative diagnostics: line 5: `//~ERROR E0433` | line 6: `//~ERROR E0432`
- Source comments that document intent: line 2: `// May not matter, since people can use them with a nightly feature.` | line 3: `// However this tests to guarantee they don't leak out via portable_simd,` | line 4: `// and thus don't accidentally get stabilized.`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
