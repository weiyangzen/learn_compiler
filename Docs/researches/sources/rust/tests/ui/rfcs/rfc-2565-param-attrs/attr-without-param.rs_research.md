# Research: sources/rust/tests/ui/rfcs/rfc-2565-param-attrs/attr-without-param.rs

## Purpose
- This Rust UI test focuses on attributes on function parameters. It is contains inline expected diagnostics, using a compact crate to pin compiler behavior for `attr-without-param.rs`.

## Important APIs/Data Structures
- Declared items include 4 fns, 1 trait: `fn f`, `fn f`, `trait T`, `fn f`, `fn main`.
- Notable crate/item attributes: `#[cfg(false)]`.
- Diagnostic-bearing constructs are marked by inline `//~` annotations such as `ERROR expected parameter name, found `)``, `ERROR expected argument name, found `)``.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Inline `//~` annotations identify the exact statements or items expected to produce diagnostics, so control-flow changes can affect stderr normalization.

## Dependencies
- The file depends primarily on the Rust standard prelude and compiletest harness directives in its own source.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `edition:2015`.
- Expected diagnostics are embedded inline rather than inferred from external documentation; stderr baselines must stay aligned with these annotations.

## Risks
- Diagnostic wording, span placement, and suggestion applicability are brittle because the test asserts specific compiler errors or notes in source annotations.

## Test/Build Signals
- Compiletest directives: `edition:2015`.
- Inline diagnostic annotations: 2 total (2 error-oriented, 0 warning-oriented, 0 note/help-oriented by text scan).

## Source-Local Evidence
- Line count: 17; non-empty lines: 14.
- Item count by scan: 5; inline diagnostic count: 2; directive count: 1.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
