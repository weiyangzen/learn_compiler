# Research: sources/rust/tests/ui/rfcs/rfc-2126-crate-paths/crate-path-non-absolute.rs

## Purpose
- This Rust UI test focuses on crate path parsing and diagnostics. It is contains inline expected diagnostics, using a compact crate to pin compiler behavior for `crate-path-non-absolute.rs`.

## Important APIs/Data Structures
- Declared items include 1 struct, 2 fns: `struct S`, `fn f`, `fn main`.
- Diagnostic-bearing constructs are marked by inline `//~` annotations such as `ERROR: `crate` in paths can only be used in start position`, `ERROR: global paths cannot start with `crate``.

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
- Line count: 12; non-empty lines: 10.
- Item count by scan: 3; inline diagnostic count: 2; directive count: 1.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
