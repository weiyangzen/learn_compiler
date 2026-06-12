# Research: sources/rust/tests/ui/rfcs/rfc-0000-never_patterns/unreachable.rs

## Purpose
- This Rust UI test focuses on never pattern parsing, type checking, reachability, and binding behavior. It is contains inline expected diagnostics, using a compact crate to pin compiler behavior for `unreachable.rs`.

## Important APIs/Data Structures
- Declared items include 1 enum, 2 fns: `enum Void`, `fn main`, `fn foo`.
- Notable crate/item attributes: `#![feature(exhaustive_patterns)]`, `#![feature(never_patterns)]`, `#![allow(incomplete_features)]`, `#![allow(dead_code, unreachable_code)]`, `#![deny(unreachable_patterns)]`, `#[derive(Copy, Clone)]`.
- Diagnostic-bearing constructs are marked by inline `//~` annotations such as `^ ERROR unreachable`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover match arms and pattern checking; let-pattern control flow.
- Inline `//~` annotations identify the exact statements or items expected to produce diagnostics, so control-flow changes can affect stderr normalization.

## Dependencies
- Feature gates/unstable switches: `exhaustive_patterns`, `never_patterns`.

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
- Line count: 29; non-empty lines: 25.
- Item count by scan: 3; inline diagnostic count: 1; directive count: 0.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
