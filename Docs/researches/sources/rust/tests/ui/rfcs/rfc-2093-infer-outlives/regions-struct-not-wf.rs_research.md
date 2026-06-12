# Research: sources/rust/tests/ui/rfcs/rfc-2093-infer-outlives/regions-struct-not-wf.rs

## Purpose
- This Rust UI test focuses on inferred outlives requirements for nominal types. It is contains inline expected diagnostics, using a compact crate to pin compiler behavior for `regions-struct-not-wf.rs`.
- Source comments describe intent: Various examples of structs whose fields are not well-formed..

## Important APIs/Data Structures
- Declared items include 2 traits, 5 types, 1 struct, 1 fn: `trait Trait`, `type Out`, `trait Trait1`, `type Out`, `type Out`, `struct RefOk`, `type Out`, `type Out`, `fn main`.
- Notable crate/item attributes: `#![allow(dead_code)]`.
- Diagnostic-bearing constructs are marked by inline `//~` annotations such as `ERROR `T` may not live long enough`, `ERROR reference has a longer lifetime than the data`.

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
- Inline diagnostic annotations: 2 total (2 error-oriented, 0 warning-oriented, 0 note/help-oriented by text scan).

## Source-Local Evidence
- Line count: 28; non-empty lines: 21.
- Item count by scan: 9; inline diagnostic count: 2; directive count: 0.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
