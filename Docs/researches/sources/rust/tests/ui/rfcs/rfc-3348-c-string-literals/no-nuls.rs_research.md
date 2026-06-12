# Research: sources/rust/tests/ui/rfcs/rfc-3348-c-string-literals/no-nuls.rs

## Purpose
- This Rust UI test focuses on C string literal lexing, typing, and diagnostics. It is contains inline expected diagnostics, using a compact crate to pin compiler behavior for `no-nuls.rs`.
- Source comments describe intent: The null char check for C string literals was originally implemented after / expansion, which meant the first five strings in this file triggered errors, / and the remaining ten did not. But this is different to all the other.

## Important APIs/Data Structures
- Declared items include 3 fns, 1 macro: `fn main`, `macro empty`, `fn test`, `fn test_empty`.
- Notable crate/item attributes: `#[cfg(FALSE)]`.
- Diagnostic-bearing constructs are marked by inline `//~` annotations such as `ERROR null characters in C string literals`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Inline `//~` annotations identify the exact statements or items expected to produce diagnostics, so control-flow changes can affect stderr normalization.

## Dependencies
- The file depends primarily on the Rust standard prelude and compiletest harness directives in its own source.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `edition: 2021`.
- Expected diagnostics are embedded inline rather than inferred from external documentation; stderr baselines must stay aligned with these annotations.

## Risks
- Diagnostic wording, span placement, and suggestion applicability are brittle because the test asserts specific compiler errors or notes in source annotations.

## Test/Build Signals
- Compiletest directives: `edition: 2021`.
- Inline diagnostic annotations: 1 total (1 error-oriented, 0 warning-oriented, 0 note/help-oriented by text scan).

## Source-Local Evidence
- Line count: 42; non-empty lines: 37.
- Item count by scan: 4; inline diagnostic count: 1; directive count: 1.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
