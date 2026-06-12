# Research: sources/rust/tests/ui/rfcs/rfc-2396-target_feature-11/issue-108645-target-feature-on-main.rs

## Purpose
- This Rust UI test focuses on target_feature attributes, safety, and function pointer interactions. It is contains inline expected diagnostics, using a compact crate to pin compiler behavior for `issue-108645-target-feature-on-main.rs`.

## Important APIs/Data Structures
- Declared items include 1 fn: `fn main`.
- Notable crate/item attributes: `#[target_feature(enable = "avx2")]`.
- Diagnostic-bearing constructs are marked by inline `//~` annotations such as `^ ERROR `main` function is not allowed to have `#[target_feature]``.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Inline `//~` annotations identify the exact statements or items expected to produce diagnostics, so control-flow changes can affect stderr normalization.

## Dependencies
- Feature gates/unstable switches: `enable = "avx2"`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `only-x86_64`.
- Expected diagnostics are embedded inline rather than inferred from external documentation; stderr baselines must stay aligned with these annotations.

## Risks
- Diagnostic wording, span placement, and suggestion applicability are brittle because the test asserts specific compiler errors or notes in source annotations.
- Feature-gated syntax can change parser, lowering, or type-check paths; removing or stabilizing a feature gate may require revisiting this test.

## Test/Build Signals
- Compiletest directives: `only-x86_64`.
- Inline diagnostic annotations: 1 total (1 error-oriented, 0 warning-oriented, 0 note/help-oriented by text scan).

## Source-Local Evidence
- Line count: 5; non-empty lines: 4.
- Item count by scan: 1; inline diagnostic count: 1; directive count: 1.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
