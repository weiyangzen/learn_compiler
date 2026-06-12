# Research: sources/rust/tests/ui/rfcs/rfc-2008-non-exhaustive/uninhabited/indirect_match_with_exhaustive_patterns.rs

## Purpose
- This Rust UI test focuses on non-exhaustive struct, enum, variant, and uninhabited-type semantics. It is contains inline expected diagnostics, using a compact crate to pin compiler behavior for `indirect_match_with_exhaustive_patterns.rs`.
- Source comments describe intent: This test checks that an empty match on a non-exhaustive uninhabited type through a level of / indirection from an extern crate will not compile. In particular, this enables the / `exhaustive_patterns` feature as this can change the branch used in the compiler to determine.

## Important APIs/Data Structures
- Declared items include 1 struct, 5 fns: `struct A`, `fn cannot_empty_match_on_empty_enum_to_anything`, `fn cannot_empty_match_on_empty_struct_to_anything`, `fn cannot_empty_match_on_empty_tuple_struct_to_anything`, `fn cannot_empty_match_on_enum_with_empty_variants_struct_to_anything`, `fn main`.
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
- Line count: 39; non-empty lines: 30.
- Item count by scan: 6; inline diagnostic count: 1; directive count: 1.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
