# Research: sources/rust/tests/ui/rfcs/impl-trait/higher-ranked-regions-diag.rs

## Purpose
- This Rust UI test focuses on higher-ranked region diagnostics for impl Trait and TAIT. It is contains inline expected diagnostics, using a compact crate to pin compiler behavior for `higher-ranked-regions-diag.rs`.
- Source comments describe intent: Regression test for #97099. / This was an ICE because `impl Sized` captures the lifetime 'a..

## Important APIs/Data Structures
- Declared items include 1 trait, 2 types, 1 struct, 3 fns: `trait Trait`, `type Assoc`, `struct Foo`, `type Assoc`, `fn foo`, `fn bar`, `fn main`.
- Diagnostic-bearing constructs are marked by inline `//~` annotations such as `^ ERROR hidden type for `impl Sized` captures lifetime that does not appear in bounds`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Inline `//~` annotations identify the exact statements or items expected to produce diagnostics, so control-flow changes can affect stderr normalization.

## Dependencies
- The file depends primarily on the Rust standard prelude and compiletest harness directives in its own source.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Expected diagnostics are embedded inline rather than inferred from external documentation; stderr baselines must stay aligned with these annotations.

## Risks
- Diagnostic wording, span placement, and suggestion applicability are brittle because the test asserts specific compiler errors or notes in source annotations.

## Test/Build Signals
- No explicit `//@` mode directive appears, so the default UI compile/check behavior applies.
- Inline diagnostic annotations: 1 total (1 error-oriented, 0 warning-oriented, 0 note/help-oriented by text scan).

## Source-Local Evidence
- Line count: 23; non-empty lines: 17.
- Item count by scan: 7; inline diagnostic count: 1; directive count: 0.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
