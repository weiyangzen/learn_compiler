# Research: sources/rust/tests/ui/rfcs/rfc-0000-never_patterns/diverges-not.rs

## Purpose
- This Rust UI test focuses on never pattern parsing, type checking, reachability, and binding behavior. It is contains inline expected diagnostics, using a compact crate to pin compiler behavior for `diverges-not.rs`.
- Source comments describe intent: Contrast with `./diverges.rs`: merely having an empty type around isn't enough to diverge. / Don't confuse this with a `let !` statement..

## Important APIs/Data Structures
- Declared items include 8 fns, 1 enum: `fn main`, `enum Void`, `fn wild_void`, `fn wild_let`, `fn wild_match`, `fn binding_void`, `fn binding_let`, `fn binding_match`, `fn let_chain`.
- Notable crate/item attributes: `#![feature(never_patterns)]`, `#![allow(incomplete_features)]`, `#![deny(unreachable_patterns)]`.
- Diagnostic-bearing constructs are marked by inline `//~` annotations such as `^ ERROR: mismatched types`, `ERROR: mismatched types`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover match arms and pattern checking; let-pattern control flow; unsafe function or ABI boundaries.
- Inline `//~` annotations identify the exact statements or items expected to produce diagnostics, so control-flow changes can affect stderr normalization.

## Dependencies
- Feature gates/unstable switches: `never_patterns`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `edition: 2024`.
- Expected diagnostics are embedded inline rather than inferred from external documentation; stderr baselines must stay aligned with these annotations.

## Risks
- Diagnostic wording, span placement, and suggestion applicability are brittle because the test asserts specific compiler errors or notes in source annotations.
- Feature-gated syntax can change parser, lowering, or type-check paths; removing or stabilizing a feature gate may require revisiting this test.

## Test/Build Signals
- Compiletest directives: `edition: 2024`.
- Inline diagnostic annotations: 2 total (2 error-oriented, 0 warning-oriented, 0 note/help-oriented by text scan).

## Source-Local Evidence
- Line count: 56; non-empty lines: 46.
- Item count by scan: 9; inline diagnostic count: 2; directive count: 1.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
