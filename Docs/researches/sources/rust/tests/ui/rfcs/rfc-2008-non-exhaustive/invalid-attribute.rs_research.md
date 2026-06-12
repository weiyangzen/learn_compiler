# Research: sources/rust/tests/ui/rfcs/rfc-2008-non-exhaustive/invalid-attribute.rs

## Purpose
- This Rust UI test focuses on non-exhaustive struct, enum, variant, and uninhabited-type semantics. It is contains inline expected diagnostics, using a compact crate to pin compiler behavior for `invalid-attribute.rs`.

## Important APIs/Data Structures
- Declared items include 1 struct, 1 trait, 1 union, 1 fn: `struct Foo`, `trait Bar`, `union Baz`, `fn main`.
- Notable crate/item attributes: `#[non_exhaustive(anything)]`, `#[non_exhaustive]`.
- Diagnostic-bearing constructs are marked by inline `//~` annotations such as `^ ERROR malformed `non_exhaustive` attribute`, `^ ERROR attribute cannot be used on`.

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
- Line count: 16; non-empty lines: 13.
- Item count by scan: 4; inline diagnostic count: 2; directive count: 0.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
