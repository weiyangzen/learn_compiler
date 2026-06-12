# Research: sources/rust/tests/ui/rfcs/rfc-2008-non-exhaustive/uninhabited/coercions.rs

## Purpose
- This Rust UI test focuses on non-exhaustive struct, enum, variant, and uninhabited-type semantics. It is contains inline expected diagnostics, using a compact crate to pin compiler behavior for `coercions.rs`.
- Source comments describe intent: This test checks that uninhabited non-exhaustive types cannot coerce to any type, as the never / type can..

## Important APIs/Data Structures
- Declared items include 1 struct, 6 fns: `struct A`, `fn can_coerce_never_type_to_anything`, `fn cannot_coerce_empty_enum_to_anything`, `fn cannot_coerce_empty_tuple_struct_to_anything`, `fn cannot_coerce_empty_struct_to_anything`, `fn cannot_coerce_enum_with_empty_variants_to_anything`, `fn main`.
- Notable crate/item attributes: `#![feature(never_type)]`.
- Diagnostic-bearing constructs are marked by inline `//~` annotations such as `ERROR mismatched types`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Inline `//~` annotations identify the exact statements or items expected to produce diagnostics, so control-flow changes can affect stderr normalization.

## Dependencies
- Compile-test auxiliary crates: `uninhabited.rs`.
- External crates imported in the test crate: `uninhabited`.
- Feature gates/unstable switches: `never_type`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `aux-build:uninhabited.rs`.
- Auxiliary build outputs must be available before this test is compiled, tying it to the neighboring auxiliary crate names listed above.
- Expected diagnostics are embedded inline rather than inferred from external documentation; stderr baselines must stay aligned with these annotations.

## Risks
- Diagnostic wording, span placement, and suggestion applicability are brittle because the test asserts specific compiler errors or notes in source annotations.
- Feature-gated syntax can change parser, lowering, or type-check paths; removing or stabilizing a feature gate may require revisiting this test.
- Auxiliary crate coupling means crate names, visibility, and metadata flags must remain consistent across files.
- ABI/linkage details are platform-sensitive; compiletest revisions or target filters must guard unsupported configurations.

## Test/Build Signals
- Compiletest directives: `aux-build:uninhabited.rs`.
- Inline diagnostic annotations: 1 total (1 error-oriented, 0 warning-oriented, 0 note/help-oriented by text scan).

## Source-Local Evidence
- Line count: 38; non-empty lines: 28.
- Item count by scan: 7; inline diagnostic count: 1; directive count: 1.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
