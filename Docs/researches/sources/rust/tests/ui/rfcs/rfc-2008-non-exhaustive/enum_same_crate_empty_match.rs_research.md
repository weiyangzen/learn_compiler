# Research: sources/rust/tests/ui/rfcs/rfc-2008-non-exhaustive/enum_same_crate_empty_match.rs

## Purpose
- This Rust UI test focuses on non-exhaustive struct, enum, variant, and uninhabited-type semantics. It is contains inline expected diagnostics, using a compact crate to pin compiler behavior for `enum_same_crate_empty_match.rs`.

## Important APIs/Data Structures
- Declared items include 3 enums, 2 fns: `enum NonExhaustiveEnum`, `enum NormalEnum`, `enum EmptyNonExhaustiveEnum`, `fn empty_non_exhaustive`, `fn main`.
- Notable crate/item attributes: `#![deny(unreachable_patterns)]`, `#[non_exhaustive]`.
- Diagnostic-bearing constructs are marked by inline `//~` annotations such as `^ NOTE not covered`, `ERROR unreachable pattern`, `^ ERROR `NonExhaustiveEnum::Unit`, `NonExhaustiveEnum::Tuple(_)` and `NonExhaustiveEnum::Struct { .. }` not covered [E0004]`, `^ ERROR `NormalEnum::Unit`, `NormalEnum::Tuple(_)` and `NormalEnum::Struct { .. }` not covered [E0004]`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover match arms and pattern checking.
- Inline `//~` annotations identify the exact statements or items expected to produce diagnostics, so control-flow changes can affect stderr normalization.

## Dependencies
- The file depends primarily on the Rust standard prelude and compiletest harness directives in its own source.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `dont-require-annotations: NOTE`.
- Expected diagnostics are embedded inline rather than inferred from external documentation; stderr baselines must stay aligned with these annotations.

## Risks
- Diagnostic wording, span placement, and suggestion applicability are brittle because the test asserts specific compiler errors or notes in source annotations.

## Test/Build Signals
- Compiletest directives: `dont-require-annotations: NOTE`.
- Inline diagnostic annotations: 4 total (3 error-oriented, 0 warning-oriented, 1 note/help-oriented by text scan).

## Source-Local Evidence
- Line count: 39; non-empty lines: 33.
- Item count by scan: 5; inline diagnostic count: 4; directive count: 1.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
