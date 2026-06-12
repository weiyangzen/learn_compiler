# Research: sources/rust/tests/ui/rfcs/rfc-2091-track-caller/macro-declaration.rs

## Purpose
- This Rust UI test focuses on track_caller propagation, restrictions, and caller-location behavior. It is expected to type-check successfully, and contains inline expected diagnostics, using a compact crate to pin compiler behavior for `macro-declaration.rs`.
- Source comments describe intent: See https:github.com/rust-lang/rust/issues/95151.

## Important APIs/Data Structures
- Declared items include 1 macro, 1 fn: `macro _foo`, `fn main`.
- Notable crate/item attributes: `#[track_caller]`.
- Diagnostic-bearing constructs are marked by inline `//~` annotations such as `^ WARN attribute cannot be used on macro defs`, `| WARN previously accepted`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Inline `//~` annotations identify the exact statements or items expected to produce diagnostics, so control-flow changes can affect stderr normalization.

## Dependencies
- The file depends primarily on the Rust standard prelude and compiletest harness directives in its own source.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `check-pass`.
- Expected diagnostics are embedded inline rather than inferred from external documentation; stderr baselines must stay aligned with these annotations.

## Risks
- Diagnostic wording, span placement, and suggestion applicability are brittle because the test asserts specific compiler errors or notes in source annotations.
- Caller-location propagation is sensitive to MIR optimization, inlining, shims, trait dispatch, and macro expansion.

## Test/Build Signals
- Compiletest directives: `check-pass`.
- Inline diagnostic annotations: 2 total (0 error-oriented, 2 warning-oriented, 0 note/help-oriented by text scan).

## Source-Local Evidence
- Line count: 12; non-empty lines: 10.
- Item count by scan: 2; inline diagnostic count: 2; directive count: 1.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
