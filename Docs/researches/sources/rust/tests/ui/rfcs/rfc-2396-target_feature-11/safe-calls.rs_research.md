# Research: sources/rust/tests/ui/rfcs/rfc-2396-target_feature-11/safe-calls.rs

## Purpose
- This Rust UI test focuses on target_feature attributes, safety, and function pointer interactions. It is contains inline expected diagnostics, using a compact crate to pin compiler behavior for `safe-calls.rs`.
- Source comments describe intent: Set the base cpu explicitly, in case the default has been changed..

## Important APIs/Data Structures
- Declared items include 4 consts, 8 fns, 1 struct: `const fn`, `const fn`, `fn avx_bmi2`, `struct Quux`, `fn avx_bmi2`, `fn foo`, `fn bar`, `fn baz`, `fn qux`, `const _`, `const _`, `fn needs_unsafe_block`, ... plus 1 more.
- Notable crate/item attributes: `#[target_feature(enable = "sse2")]`, `#[target_feature(enable = "fxsr")]`, `#[target_feature(enable = "avx")]`, `#[target_feature(enable = "bmi2")]`, `#[deny(unsafe_op_in_unsafe_fn)]`.
- Diagnostic-bearing constructs are marked by inline `//~` annotations such as `^ ERROR call to function `sse2` with `#[target_feature]` is unsafe`, `^ ERROR call to function `avx_bmi2` with `#[target_feature]` is unsafe`, `^ ERROR call to function `Quux::avx_bmi2` with `#[target_feature]` is unsafe`, `^ ERROR call to function `sse2_and_fxsr` with `#[target_feature]` is unsafe`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover unsafe function or ABI boundaries.
- Inline `//~` annotations identify the exact statements or items expected to produce diagnostics, so control-flow changes can affect stderr normalization.

## Dependencies
- Feature gates/unstable switches: `enable = "sse2"`, `enable = "fxsr"`, `enable = "avx"`, `enable = "bmi2"`.
- Harness compile flags: `-C target-cpu=x86-64`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `only-x86_64`; `compile-flags: -C target-cpu=x86-64`.
- Expected diagnostics are embedded inline rather than inferred from external documentation; stderr baselines must stay aligned with these annotations.

## Risks
- Diagnostic wording, span placement, and suggestion applicability are brittle because the test asserts specific compiler errors or notes in source annotations.
- Feature-gated syntax can change parser, lowering, or type-check paths; removing or stabilizing a feature gate may require revisiting this test.

## Test/Build Signals
- Compiletest directives: `only-x86_64`; `compile-flags: -C target-cpu=x86-64`.
- Inline diagnostic annotations: 4 total (4 error-oriented, 0 warning-oriented, 0 note/help-oriented by text scan).

## Source-Local Evidence
- Line count: 71; non-empty lines: 58.
- Item count by scan: 13; inline diagnostic count: 4; directive count: 2.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
