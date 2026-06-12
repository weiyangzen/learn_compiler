# Research: sources/rust/tests/ui/rfcs/rfc-0000-never_patterns/parse.rs

## Purpose
- This Rust UI test focuses on never pattern parsing, type checking, reachability, and binding behavior. It is contains inline expected diagnostics, using a compact crate to pin compiler behavior for `parse.rs`.

## Important APIs/Data Structures
- Declared items include 1 enum, 3 fns, 1 macro: `enum Void`, `fn main`, `macro never`, `fn parse`, `fn foo`.
- Notable crate/item attributes: `#![feature(never_patterns)]`, `#![allow(incomplete_features)]`.
- Diagnostic-bearing constructs are marked by inline `//~` annotations such as `^ ERROR expected `,` following `match` arm`, `| ERROR guard on a never pattern`, `^ ERROR guard on a never pattern`, `^ ERROR expected one of`, `^ ERROR `let` bindings require top-level or-patterns in parentheses`, `... plus 1 more`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover match arms and pattern checking.
- Inline `//~` annotations identify the exact statements or items expected to produce diagnostics, so control-flow changes can affect stderr normalization.

## Dependencies
- Feature gates/unstable switches: `never_patterns`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Expected diagnostics are embedded inline rather than inferred from external documentation; stderr baselines must stay aligned with these annotations.

## Risks
- Diagnostic wording, span placement, and suggestion applicability are brittle because the test asserts specific compiler errors or notes in source annotations.
- Feature-gated syntax can change parser, lowering, or type-check paths; removing or stabilizing a feature gate may require revisiting this test.

## Test/Build Signals
- No explicit `//@` mode directive appears, so the default UI compile/check behavior applies.
- Inline diagnostic annotations: 6 total (6 error-oriented, 0 warning-oriented, 0 note/help-oriented by text scan).

## Source-Local Evidence
- Line count: 77; non-empty lines: 70.
- Item count by scan: 5; inline diagnostic count: 6; directive count: 0.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
