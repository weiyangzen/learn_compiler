# Research: sources/rust/tests/ui/rfcs/rfc-2091-track-caller/caller-location-fnptr-rt-ctfe-equiv.rs

## Purpose
- This Rust UI test focuses on track_caller propagation, restrictions, and caller-location behavior. It is expected to compile and run successfully, and contains inline expected diagnostics, using a compact crate to pin compiler behavior for `caller-location-fnptr-rt-ctfe-equiv.rs`.
- Source comments describe intent: Ensure that a `#[track_caller]` function, returning `caller_location()`, / which coerced (to a function pointer) and called, inside a `const fn`, / in turn called, results in the same output irrespective of whether.

## Important APIs/Data Structures
- Declared items include 1 type, 3 consts, 1 fn: `type L`, `const fn`, `const fn`, `fn main`, `const CONSTANT`.
- Notable crate/item attributes: `#![feature(core_intrinsics)]`, `#[track_caller]`.
- Diagnostic-bearing constructs are marked by inline `//~` annotations such as `? WARN skipping const checks`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover explicit return expressions; runtime assertions/macros: `assert_eq!`.
- Inline `//~` annotations identify the exact statements or items expected to produce diagnostics, so control-flow changes can affect stderr normalization.

## Dependencies
- Feature gates/unstable switches: `core_intrinsics`.
- Harness compile flags: `-Z unleash-the-miri-inside-of-you`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `run-pass`; `compile-flags: -Z unleash-the-miri-inside-of-you`.
- Expected diagnostics are embedded inline rather than inferred from external documentation; stderr baselines must stay aligned with these annotations.

## Risks
- Diagnostic wording, span placement, and suggestion applicability are brittle because the test asserts specific compiler errors or notes in source annotations.
- Feature-gated syntax can change parser, lowering, or type-check paths; removing or stabilizing a feature gate may require revisiting this test.
- Runtime assertions or drop-order checks can become flaky only if evaluation order, optimization, or panic location behavior changes.
- Caller-location propagation is sensitive to MIR optimization, inlining, shims, trait dispatch, and macro expansion.

## Test/Build Signals
- Compiletest directives: `run-pass`; `compile-flags: -Z unleash-the-miri-inside-of-you`.
- Inline diagnostic annotations: 1 total (0 error-oriented, 1 warning-oriented, 0 note/help-oriented by text scan).
- Runtime/check assertions or macros observed: `assert_eq!`.

## Source-Local Evidence
- Line count: 34; non-empty lines: 26.
- Item count by scan: 5; inline diagnostic count: 1; directive count: 2.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
