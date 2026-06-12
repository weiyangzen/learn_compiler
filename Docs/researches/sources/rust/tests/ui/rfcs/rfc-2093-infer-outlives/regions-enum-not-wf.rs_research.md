# Research: sources/rust/tests/ui/rfcs/rfc-2093-infer-outlives/regions-enum-not-wf.rs

## Purpose
- This Rust UI test focuses on inferred outlives requirements for nominal types. It is contains inline expected diagnostics, using a compact crate to pin compiler behavior for `regions-enum-not-wf.rs`.
- Source comments describe intent: Various examples of structs whose fields are not well-formed. / This is now well formed. RFC 2093.

## Important APIs/Data Structures
- Declared items include 1 trait, 3 types, 5 enums, 1 fn: `trait Dummy`, `type Out`, `type Out`, `type RequireOutlives`, `enum Ref1`, `enum Ref2`, `enum RefOk`, `enum RefIndirect`, `enum RefDouble`, `fn main`.
- Notable crate/item attributes: `#![allow(dead_code)]`.
- Diagnostic-bearing constructs are marked by inline `//~` annotations such as `ERROR the parameter type `T` may not live long enough`, `^ ERROR the parameter type `T` may not live long enough [E0309]`, `| ERROR the parameter type `T` may not live long enough [E0309]`.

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
- Inline diagnostic annotations: 3 total (3 error-oriented, 0 warning-oriented, 0 note/help-oriented by text scan).

## Source-Local Evidence
- Line count: 40; non-empty lines: 32.
- Item count by scan: 10; inline diagnostic count: 3; directive count: 0.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
