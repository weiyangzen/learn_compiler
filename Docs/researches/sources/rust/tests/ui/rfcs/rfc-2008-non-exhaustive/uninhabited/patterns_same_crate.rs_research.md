# Research: sources/rust/tests/ui/rfcs/rfc-2008-non-exhaustive/uninhabited/patterns_same_crate.rs

## Purpose
- This Rust UI test focuses on non-exhaustive struct, enum, variant, and uninhabited-type semantics. It is contains inline expected diagnostics, using a compact crate to pin compiler behavior for `patterns_same_crate.rs`.
- Source comments describe intent: This test checks that non-exhaustive types that would normally be considered uninhabited within / the defining crate are still considered uninhabited..

## Important APIs/Data Structures
- Declared items include 3 enums, 2 structs, 6 fns: `enum UninhabitedEnum`, `struct UninhabitedTupleStruct`, `struct UninhabitedStruct`, `enum UninhabitedVariants`, `enum PartiallyInhabitedVariants`, `fn uninhabited_enum`, `fn uninhabited_variant`, `fn partially_inhabited_variant`, `fn uninhabited_struct`, `fn uninhabited_tuple_struct`, `fn main`.
- Notable crate/item attributes: `#![feature(exhaustive_patterns)]`, `#![deny(unreachable_patterns)]`, `#![feature(never_type)]`, `#[non_exhaustive]`, `#[non_exhaustive] Tuple(!),`, `#[non_exhaustive] Struct { x: ! }`.
- Diagnostic-bearing constructs are marked by inline `//~` annotations such as `ERROR unreachable pattern`, `^ ERROR unreachable pattern`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover match arms and pattern checking; let-pattern control flow.
- Inline `//~` annotations identify the exact statements or items expected to produce diagnostics, so control-flow changes can affect stderr normalization.

## Dependencies
- Feature gates/unstable switches: `exhaustive_patterns`, `never_type`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Expected diagnostics are embedded inline rather than inferred from external documentation; stderr baselines must stay aligned with these annotations.

## Risks
- Diagnostic wording, span placement, and suggestion applicability are brittle because the test asserts specific compiler errors or notes in source annotations.
- Feature-gated syntax can change parser, lowering, or type-check paths; removing or stabilizing a feature gate may require revisiting this test.

## Test/Build Signals
- No explicit `//@` mode directive appears, so the default UI compile/check behavior applies.
- Inline diagnostic annotations: 2 total (2 error-oriented, 0 warning-oriented, 0 note/help-oriented by text scan).

## Source-Local Evidence
- Line count: 71; non-empty lines: 55.
- Item count by scan: 11; inline diagnostic count: 2; directive count: 0.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
