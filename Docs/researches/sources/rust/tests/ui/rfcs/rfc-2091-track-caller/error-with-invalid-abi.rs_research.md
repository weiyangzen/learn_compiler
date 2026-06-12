# Research: sources/rust/tests/ui/rfcs/rfc-2091-track-caller/error-with-invalid-abi.rs

## Purpose
- This Rust UI test focuses on track_caller propagation, restrictions, and caller-location behavior. It is contains inline expected diagnostics, using a compact crate to pin compiler behavior for `error-with-invalid-abi.rs`.

## Important APIs/Data Structures
- Declared items include 8 fns, 1 struct: `fn c_fn`, `fn rust_fn`, `fn c_extern`, `fn rust_extern`, `struct S`, `fn c_method`, `fn rust_method`, `fn extern_missing_abi`, `fn main`.
- Notable crate/item attributes: `#[track_caller]`, `#[rustfmt::skip] // rustfmt will insert the implicit "C"`.
- Diagnostic-bearing constructs are marked by inline `//~` annotations such as `^ ERROR `#[track_caller]` can only be used with the Rust ABI`, `^ WARN `extern` declarations without an explicit ABI are deprecated`.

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
- ABI/linkage details are platform-sensitive; compiletest revisions or target filters must guard unsupported configurations.
- Caller-location propagation is sensitive to MIR optimization, inlining, shims, trait dispatch, and macro expansion.

## Test/Build Signals
- No explicit `//@` mode directive appears, so the default UI compile/check behavior applies.
- Inline diagnostic annotations: 2 total (1 error-oriented, 1 warning-oriented, 0 note/help-oriented by text scan).

## Source-Local Evidence
- Line count: 36; non-empty lines: 28.
- Item count by scan: 9; inline diagnostic count: 2; directive count: 0.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
