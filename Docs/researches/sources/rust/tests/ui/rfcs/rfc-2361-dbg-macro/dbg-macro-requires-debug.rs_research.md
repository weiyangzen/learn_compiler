# Research: sources/rust/tests/ui/rfcs/rfc-2361-dbg-macro/dbg-macro-requires-debug.rs

## Purpose
- This Rust UI test focuses on dbg! macro semantics. It is contains inline expected diagnostics, using a compact crate to pin compiler behavior for `dbg-macro-requires-debug.rs`.
- Source comments describe intent: Test ensuring that `dbg!(expr)` requires the passed type to implement `Debug`. / `dbg!` shouldn't tell the user about format literal syntax; the user didn't write one..

## Important APIs/Data Structures
- Declared items include 1 struct, 1 fn: `struct NotDebug`, `fn main`.
- Diagnostic-bearing constructs are marked by inline `//~` annotations such as `ERROR `NotDebug` doesn't implement `Debug``.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover runtime assertions/macros: `dbg!`.
- Inline `//~` annotations identify the exact statements or items expected to produce diagnostics, so control-flow changes can affect stderr normalization.

## Dependencies
- The file depends primarily on the Rust standard prelude and compiletest harness directives in its own source.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `forbid-output: cannot be formatted using`.
- Expected diagnostics are embedded inline rather than inferred from external documentation; stderr baselines must stay aligned with these annotations.

## Risks
- Diagnostic wording, span placement, and suggestion applicability are brittle because the test asserts specific compiler errors or notes in source annotations.

## Test/Build Signals
- Compiletest directives: `forbid-output: cannot be formatted using`.
- Inline diagnostic annotations: 1 total (1 error-oriented, 0 warning-oriented, 0 note/help-oriented by text scan).
- Runtime/check assertions or macros observed: `dbg!`.

## Source-Local Evidence
- Line count: 10; non-empty lines: 8.
- Item count by scan: 2; inline diagnostic count: 1; directive count: 1.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
