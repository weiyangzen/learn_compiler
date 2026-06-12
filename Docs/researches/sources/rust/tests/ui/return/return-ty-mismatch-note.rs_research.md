# Research: sources/rust/tests/ui/return/return-ty-mismatch-note.rs

## Purpose
- This Rust UI test focuses on return typing and diagnostics. It is contains inline expected diagnostics, using a compact crate to pin compiler behavior for `return-ty-mismatch-note.rs`.
- Source comments describe intent: Checks existence or absence of a note for "a caller chooses ty for ty param" upon return ty / mismatch. / This case was reported in <https:github.com/rust-lang/rust/issues/126547> where it doesn't.

## Important APIs/Data Structures
- Declared items include 5 fns: `fn f`, `fn g`, `fn h`, `fn k`, `fn main`.
- Diagnostic-bearing constructs are marked by inline `//~` annotations such as `ERROR mismatched types`, `^ ERROR mismatched types`, `| ERROR mismatched types`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover explicit return expressions.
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
- Line count: 30; non-empty lines: 25.
- Item count by scan: 5; inline diagnostic count: 3; directive count: 0.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
