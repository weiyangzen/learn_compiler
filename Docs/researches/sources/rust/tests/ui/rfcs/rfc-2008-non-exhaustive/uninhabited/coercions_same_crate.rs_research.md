# Research: sources/rust/tests/ui/rfcs/rfc-2008-non-exhaustive/uninhabited/coercions_same_crate.rs

## Purpose
- This Rust UI test focuses on non-exhaustive struct, enum, variant, and uninhabited-type semantics. It is contains inline expected diagnostics, using a compact crate to pin compiler behavior for `coercions_same_crate.rs`.
- Source comments describe intent: This test checks that uninhabited non-exhaustive types defined in the same crate cannot coerce / to any type, as the never type can..

## Important APIs/Data Structures
- Declared items include 2 enums, 3 structs, 6 fns: `enum UninhabitedEnum`, `struct UninhabitedTupleStruct`, `struct UninhabitedStruct`, `enum UninhabitedVariants`, `struct A`, `fn can_coerce_never_type_to_anything`, `fn cannot_coerce_empty_enum_to_anything`, `fn cannot_coerce_empty_tuple_struct_to_anything`, `fn cannot_coerce_empty_struct_to_anything`, `fn cannot_coerce_enum_with_empty_variants_to_anything`, `fn main`.
- Notable crate/item attributes: `#![feature(never_type)]`, `#[non_exhaustive]`, `#[non_exhaustive] Tuple(!),`, `#[non_exhaustive] Struct { x: ! }`.
- Diagnostic-bearing constructs are marked by inline `//~` annotations such as `ERROR mismatched types`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Inline `//~` annotations identify the exact statements or items expected to produce diagnostics, so control-flow changes can affect stderr normalization.

## Dependencies
- Feature gates/unstable switches: `never_type`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Expected diagnostics are embedded inline rather than inferred from external documentation; stderr baselines must stay aligned with these annotations.

## Risks
- Diagnostic wording, span placement, and suggestion applicability are brittle because the test asserts specific compiler errors or notes in source annotations.
- Feature-gated syntax can change parser, lowering, or type-check paths; removing or stabilizing a feature gate may require revisiting this test.

## Test/Build Signals
- No explicit `//@` mode directive appears, so the default UI compile/check behavior applies.
- Inline diagnostic annotations: 1 total (1 error-oriented, 0 warning-oriented, 0 note/help-oriented by text scan).

## Source-Local Evidence
- Line count: 45; non-empty lines: 33.
- Item count by scan: 11; inline diagnostic count: 1; directive count: 0.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
