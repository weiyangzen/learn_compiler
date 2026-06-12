# Research: sources/rust/tests/ui/rfcs/rfc-1937-termination-trait/termination-trait-test-wrong-type.rs

## Purpose
- This Rust UI test focuses on Termination trait acceptance for main and test functions. It is contains inline expected diagnostics, using a compact crate to pin compiler behavior for `termination-trait-test-wrong-type.rs`.

## Important APIs/Data Structures
- Declared items include 1 fn: `fn can_parse_zero_as_f32`.
- Notable crate/item attributes: `#[test]`.
- Diagnostic-bearing constructs are marked by inline `//~` annotations such as `ERROR`.

## Control Flow
- The file is organized around helper functions `can_parse_zero_as_f32`, which compiletest exercises by type checking the whole crate.
- Inline `//~` annotations identify the exact statements or items expected to produce diagnostics, so control-flow changes can affect stderr normalization.

## Dependencies
- Rust paths pulled into scope: `std::num::ParseFloatError`.
- Harness compile flags: `--test`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `compile-flags: --test`.
- Expected diagnostics are embedded inline rather than inferred from external documentation; stderr baselines must stay aligned with these annotations.

## Risks
- Diagnostic wording, span placement, and suggestion applicability are brittle because the test asserts specific compiler errors or notes in source annotations.

## Test/Build Signals
- Compiletest directives: `compile-flags: --test`.
- Inline diagnostic annotations: 1 total (1 error-oriented, 0 warning-oriented, 0 note/help-oriented by text scan).

## Source-Local Evidence
- Line count: 8; non-empty lines: 6.
- Item count by scan: 1; inline diagnostic count: 1; directive count: 1.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
