# Research: sources/rust/tests/ui/rfcs/rfc-0000-never_patterns/ICE-130779-never-arm-no-oatherwise-block.rs

## Purpose
- This Rust UI test focuses on never pattern parsing, type checking, reachability, and binding behavior. It is contains inline expected diagnostics, using a compact crate to pin compiler behavior for `ICE-130779-never-arm-no-oatherwise-block.rs`.

## Important APIs/Data Structures
- Declared items include 1 enum, 1 fn: `enum E`, `fn main`.
- Notable crate/item attributes: `#![feature(never_patterns)]`, `#![allow(incomplete_features)]`.
- Diagnostic-bearing constructs are marked by inline `//~` annotations such as `ERROR: a trailing `|` is not allowed in an or-pattern`, `^ ERROR: mismatched types`, `ERROR: a never pattern is always unreachable`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover match arms and pattern checking.
- Inline `//~` annotations identify the exact statements or items expected to produce diagnostics, so control-flow changes can affect stderr normalization.

## Dependencies
- Feature gates/unstable switches: `never_patterns`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Expected diagnostics are embedded inline rather than inferred from external documentation; stderr baselines must stay aligned with these annotations.

## Risks
- Diagnostic wording, span placement, and suggestion applicability are brittle because the test asserts specific compiler errors or notes in source annotations.
- Feature-gated syntax can change parser, lowering, or type-check paths; removing or stabilizing a feature gate may require revisiting this test.

## Test/Build Signals
- No explicit `//@` mode directive appears, so the default UI compile/check behavior applies.
- Inline diagnostic annotations: 3 total (3 error-oriented, 0 warning-oriented, 0 note/help-oriented by text scan).

## Source-Local Evidence
- Line count: 12; non-empty lines: 10.
- Item count by scan: 2; inline diagnostic count: 3; directive count: 0.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
