# Research: sources/rust/tests/ui/rfcs/rfc-2457-non-ascii-idents/extern_block_nonascii_forbidden.rs

## Purpose
- This Rust UI test focuses on non-ASCII identifier acceptance and restrictions. It is contains inline expected diagnostics, using a compact crate to pin compiler behavior for `extern_block_nonascii_forbidden.rs`.

## Important APIs/Data Structures
- Declared items include 1 fn: `fn main`.
- Notable crate/item attributes: `#![feature(extern_types)]`.
- Diagnostic-bearing constructs are marked by inline `//~` annotations such as `ERROR items in `extern` blocks cannot use non-ascii identifiers`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Inline `//~` annotations identify the exact statements or items expected to produce diagnostics, so control-flow changes can affect stderr normalization.

## Dependencies
- Feature gates/unstable switches: `extern_types`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Expected diagnostics are embedded inline rather than inferred from external documentation; stderr baselines must stay aligned with these annotations.

## Risks
- Diagnostic wording, span placement, and suggestion applicability are brittle because the test asserts specific compiler errors or notes in source annotations.
- Feature-gated syntax can change parser, lowering, or type-check paths; removing or stabilizing a feature gate may require revisiting this test.
- ABI/linkage details are platform-sensitive; compiletest revisions or target filters must guard unsupported configurations.

## Test/Build Signals
- No explicit `//@` mode directive appears, so the default UI compile/check behavior applies.
- Inline diagnostic annotations: 1 total (1 error-oriented, 0 warning-oriented, 0 note/help-oriented by text scan).

## Source-Local Evidence
- Line count: 9; non-empty lines: 7.
- Item count by scan: 1; inline diagnostic count: 1; directive count: 0.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
