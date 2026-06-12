# Research: sources/rust/tests/ui/rfcs/rfc-2005-default-binding-mode/const.rs

## Purpose
- This Rust UI test focuses on match ergonomics and default binding mode behavior. It is contains inline expected diagnostics, using a compact crate to pin compiler behavior for `const.rs`.
- Source comments describe intent: FIXME(tschottdorf): this test should pass..

## Important APIs/Data Structures
- Declared items include 1 struct, 1 const, 1 fn: `struct Foo`, `const FOO`, `fn main`.
- Notable crate/item attributes: `#[derive(PartialEq, Eq)]`.
- Diagnostic-bearing constructs are marked by inline `//~` annotations such as `ERROR mismatched types`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover match arms and pattern checking; runtime assertions/macros: `panic!`.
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
- Runtime/check assertions or macros observed: `panic!`.

## Source-Local Evidence
- Line count: 17; non-empty lines: 13.
- Item count by scan: 3; inline diagnostic count: 1; directive count: 0.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
