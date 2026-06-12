# Research: sources/rust/tests/ui/rfcs/rfc-2093-infer-outlives/regions-outlives-nominal-type-region-rev.rs

## Purpose
- This Rust UI test focuses on inferred outlives requirements for nominal types. It is contains inline expected diagnostics, using a compact crate to pin compiler behavior for `regions-outlives-nominal-type-region-rev.rs`.
- Source comments describe intent: Test that a nominal type (like `Foo<'a>`) outlives `'b` if its / arguments (like `'a`) outlive `'b`. / Rule OutlivesNominalType from RFC 1214..

## Important APIs/Data Structures
- Declared items include 1 struct, 1 trait, 2 types, 1 fn: `struct Foo`, `trait Trait`, `type Out`, `type Out`, `fn main`.
- Notable crate/item attributes: `#![allow(dead_code)]`.
- Diagnostic-bearing constructs are marked by inline `//~` annotations such as `ERROR reference has a longer lifetime`.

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
- Line count: 22; non-empty lines: 17.
- Item count by scan: 5; inline diagnostic count: 1; directive count: 0.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
