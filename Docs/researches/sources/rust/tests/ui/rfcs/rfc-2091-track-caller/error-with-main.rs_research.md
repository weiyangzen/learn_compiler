# Research: sources/rust/tests/ui/rfcs/rfc-2091-track-caller/error-with-main.rs

## Purpose
- This Rust UI test focuses on track_caller propagation, restrictions, and caller-location behavior. It is contains inline expected diagnostics, using a compact crate to pin compiler behavior for `error-with-main.rs`.

## Important APIs/Data Structures
- Declared items include 1 fn: `fn main`.
- Notable crate/item attributes: `#[track_caller] //~ ERROR `main` function is not allowed to be`.
- Diagnostic-bearing constructs are marked by inline `//~` annotations such as `ERROR `main` function is not allowed to be`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover runtime assertions/macros: `panic!`.
- Inline `//~` annotations identify the exact statements or items expected to produce diagnostics, so control-flow changes can affect stderr normalization.

## Dependencies
- The file depends primarily on the Rust standard prelude and compiletest harness directives in its own source.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Expected diagnostics are embedded inline rather than inferred from external documentation; stderr baselines must stay aligned with these annotations.

## Risks
- Diagnostic wording, span placement, and suggestion applicability are brittle because the test asserts specific compiler errors or notes in source annotations.
- Caller-location propagation is sensitive to MIR optimization, inlining, shims, trait dispatch, and macro expansion.

## Test/Build Signals
- No explicit `//@` mode directive appears, so the default UI compile/check behavior applies.
- Inline diagnostic annotations: 1 total (1 error-oriented, 0 warning-oriented, 0 note/help-oriented by text scan).
- Runtime/check assertions or macros observed: `panic!`.

## Source-Local Evidence
- Line count: 4; non-empty lines: 4.
- Item count by scan: 1; inline diagnostic count: 1; directive count: 0.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
