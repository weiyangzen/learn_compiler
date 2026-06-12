# Research: sources/rust/tests/ui/rfcs/rfc-2008-non-exhaustive/omitted-patterns-dont-lint-on-arm.rs

## Purpose
- This Rust UI test focuses on non-exhaustive struct, enum, variant, and uninhabited-type semantics. It is contains inline expected diagnostics, using a compact crate to pin compiler behavior for `omitted-patterns-dont-lint-on-arm.rs`.
- Source comments describe intent: Test that putting the lint level on a match arm emits a warning, as this was previously / meaningful and is no longer..

## Important APIs/Data Structures
- Declared items include 1 fn: `fn main`.
- Notable crate/item attributes: `#![feature(non_exhaustive_omitted_patterns_lint)]`, `#[deny(non_exhaustive_omitted_patterns)]`, `#[cfg_attr(lint, deny(non_exhaustive_omitted_patterns))]`, `#[cfg_attr(lint, warn(non_exhaustive_omitted_patterns))]`.
- Diagnostic-bearing constructs are marked by inline `//~` annotations such as `^ ERROR some variants are not matched explicitly`, `^^ WARN lint level must be set on the whole match`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover match arms and pattern checking.
- Inline `//~` annotations identify the exact statements or items expected to produce diagnostics, so control-flow changes can affect stderr normalization.

## Dependencies
- Compile-test auxiliary crates: `enums.rs`.
- External crates imported in the test crate: `enums`.
- Rust paths pulled into scope: `enums::NonExhaustiveEnum`.
- Feature gates/unstable switches: `non_exhaustive_omitted_patterns_lint`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `revisions: normal lint`; `aux-build:enums.rs`.
- Auxiliary build outputs must be available before this test is compiled, tying it to the neighboring auxiliary crate names listed above.
- Expected diagnostics are embedded inline rather than inferred from external documentation; stderr baselines must stay aligned with these annotations.

## Risks
- Diagnostic wording, span placement, and suggestion applicability are brittle because the test asserts specific compiler errors or notes in source annotations.
- Feature-gated syntax can change parser, lowering, or type-check paths; removing or stabilizing a feature gate may require revisiting this test.
- Auxiliary crate coupling means crate names, visibility, and metadata flags must remain consistent across files.
- ABI/linkage details are platform-sensitive; compiletest revisions or target filters must guard unsupported configurations.

## Test/Build Signals
- Compiletest directives: `revisions: normal lint`; `aux-build:enums.rs`.
- Inline diagnostic annotations: 2 total (1 error-oriented, 1 warning-oriented, 0 note/help-oriented by text scan).

## Source-Local Evidence
- Line count: 53; non-empty lines: 45.
- Item count by scan: 1; inline diagnostic count: 2; directive count: 2.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
