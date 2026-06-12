# Research: sources/rust/tests/ui/rfcs/rfc-2008-non-exhaustive/uninhabited/match_with_exhaustive_patterns.rs

## Purpose
- This Rust UI test focuses on non-exhaustive struct, enum, variant, and uninhabited-type semantics. It is contains inline expected diagnostics, using a compact crate to pin compiler behavior for `match_with_exhaustive_patterns.rs`.
- Source comments describe intent: This test checks that non-exhaustive enums are never considered uninhabited outside their / defining crate, and non-exhaustive structs are considered uninhabited the same way as normal / ones..

## Important APIs/Data Structures
- Declared items include 1 struct, 5 fns: `struct A`, `fn cannot_empty_match_on_non_exhaustive_empty_enum`, `fn empty_match_on_empty_struct`, `fn empty_match_on_empty_tuple_struct`, `fn empty_match_on_enum_with_empty_variants_struct`, `fn main`.
- Notable crate/item attributes: `#![deny(unreachable_patterns)]`, `#![feature(never_type)]`.
- Diagnostic-bearing constructs are marked by inline `//~` annotations such as `ERROR non-exhaustive patterns`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover match arms and pattern checking.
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
- Line count: 32; non-empty lines: 24.
- Item count by scan: 6; inline diagnostic count: 1; directive count: 1.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
