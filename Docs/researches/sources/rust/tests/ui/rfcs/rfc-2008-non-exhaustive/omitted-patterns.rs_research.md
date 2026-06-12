# Research: sources/rust/tests/ui/rfcs/rfc-2008-non-exhaustive/omitted-patterns.rs

## Purpose
- This Rust UI test focuses on non-exhaustive struct, enum, variant, and uninhabited-type semantics. It is contains inline expected diagnostics, using a compact crate to pin compiler behavior for `omitted-patterns.rs`.
- Source comments describe intent: Test that the `non_exhaustive_omitted_patterns` lint is triggered correctly. / Ok: without the attribute / Ok: this is a crate local non_exhaustive enum.

## Important APIs/Data Structures
- Declared items include 1 struct, 2 enums, 4 fns: `struct Foo`, `enum Bar`, `fn no_lint`, `fn main`, `fn takes_non_exhaustive`, `enum Void`, `fn void`.
- Notable crate/item attributes: `#![feature(non_exhaustive_omitted_patterns_lint, unstable_test_feature)]`, `#![deny(unreachable_patterns)]`, `#[non_exhaustive]`, `#[derive(Default)]`, `#[deny(non_exhaustive_omitted_patterns)]`, `#[allow(non_exhaustive_omitted_patterns)]`, `#[deny(unreachable_patterns)]`.
- Diagnostic-bearing constructs are marked by inline `//~` annotations such as `^ ERROR some variants are not matched explicitly`, `^^ ERROR some fields are not explicitly listed`, `^ ERROR some fields are not explicitly listed`, `^ ERROR refutable pattern in local binding`, `| NOTE pattern `&NonExhaustiveEnum::Struct { .. }` not covered`, `... plus 3 more`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover match arms and pattern checking; let-pattern control flow.
- Inline `//~` annotations identify the exact statements or items expected to produce diagnostics, so control-flow changes can affect stderr normalization.

## Dependencies
- Compile-test auxiliary crates: `enums.rs`, `unstable.rs`, `structs.rs`.
- External crates imported in the test crate: `enums`, `unstable`, `structs`.
- Rust paths pulled into scope: `structs::{FunctionalRecord, MixedVisFields, NestedStruct, NormalStruct}`, `unstable::{OnlyUnstableEnum, OnlyUnstableStruct, UnstableEnum, UnstableStruct}`.
- Feature gates/unstable switches: `non_exhaustive_omitted_patterns_lint`, `unstable_test_feature`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `dont-require-annotations: NOTE`; `aux-build:enums.rs`; `aux-build:unstable.rs`; `aux-build:structs.rs`.
- Auxiliary build outputs must be available before this test is compiled, tying it to the neighboring auxiliary crate names listed above.
- Expected diagnostics are embedded inline rather than inferred from external documentation; stderr baselines must stay aligned with these annotations.

## Risks
- Diagnostic wording, span placement, and suggestion applicability are brittle because the test asserts specific compiler errors or notes in source annotations.
- Feature-gated syntax can change parser, lowering, or type-check paths; removing or stabilizing a feature gate may require revisiting this test.
- Auxiliary crate coupling means crate names, visibility, and metadata flags must remain consistent across files.
- ABI/linkage details are platform-sensitive; compiletest revisions or target filters must guard unsupported configurations.

## Test/Build Signals
- Compiletest directives: `dont-require-annotations: NOTE`; `aux-build:enums.rs`; `aux-build:unstable.rs`; `aux-build:structs.rs`.
- Inline diagnostic annotations: 8 total (4 error-oriented, 0 warning-oriented, 4 note/help-oriented by text scan).

## Source-Local Evidence
- Line count: 275; non-empty lines: 231.
- Item count by scan: 7; inline diagnostic count: 8; directive count: 4.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
