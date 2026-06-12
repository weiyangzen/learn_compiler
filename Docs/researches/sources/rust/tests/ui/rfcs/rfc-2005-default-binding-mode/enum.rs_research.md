# Research: sources/rust/tests/ui/rfcs/rfc-2005-default-binding-mode/enum.rs

## Purpose
- This Rust UI test focuses on match ergonomics and default binding mode behavior. It is contains inline expected diagnostics, using a compact crate to pin compiler behavior for `enum.rs`.

## Important APIs/Data Structures
- Declared items include 1 enum, 1 fn: `enum Wrapper`, `fn main`.
- Diagnostic-bearing constructs are marked by inline `//~` annotations such as `ERROR cannot assign to `*x`, which is behind a `&` reference`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover let-pattern control flow; runtime assertions/macros: `panic!`.
- Inline `//~` annotations identify the exact statements or items expected to produce diagnostics, so control-flow changes can affect stderr normalization.

## Dependencies
- Rust paths pulled into scope: `Wrapper::Wrap`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Expected diagnostics are embedded inline rather than inferred from external documentation; stderr baselines must stay aligned with these annotations.

## Risks
- Diagnostic wording, span placement, and suggestion applicability are brittle because the test asserts specific compiler errors or notes in source annotations.

## Test/Build Signals
- No explicit `//@` mode directive appears, so the default UI compile/check behavior applies.
- Inline diagnostic annotations: 1 total (1 error-oriented, 0 warning-oriented, 0 note/help-oriented by text scan).
- Runtime/check assertions or macros observed: `panic!`.

## Source-Local Evidence
- Line count: 22; non-empty lines: 17.
- Item count by scan: 2; inline diagnostic count: 1; directive count: 0.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
