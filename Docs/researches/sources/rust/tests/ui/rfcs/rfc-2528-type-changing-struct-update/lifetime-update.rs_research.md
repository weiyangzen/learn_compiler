# Research: sources/rust/tests/ui/rfcs/rfc-2528-type-changing-struct-update/lifetime-update.rs

## Purpose
- This Rust UI test focuses on type-changing struct update syntax and checking. It is contains inline expected diagnostics, using a compact crate to pin compiler behavior for `lifetime-update.rs`.
- Source comments describe intent: FIXME: The error here actually comes from line 34. The / span of the error message should be corrected to line 34 / update lifetime.

## Important APIs/Data Structures
- Declared items include 3 structs, 2 fns: `struct Machine`, `struct State1`, `struct State2`, `fn update_to_state2`, `fn main`.
- Notable crate/item attributes: `#![feature(type_changing_struct_update)]`, `#[derive(Clone)]`.
- Diagnostic-bearing constructs are marked by inline `//~` annotations such as `^ ERROR `s` does not live long enough [E0597]`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Inline `//~` annotations identify the exact statements or items expected to produce diagnostics, so control-flow changes can affect stderr normalization.

## Dependencies
- Feature gates/unstable switches: `type_changing_struct_update`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Expected diagnostics are embedded inline rather than inferred from external documentation; stderr baselines must stay aligned with these annotations.

## Risks
- Diagnostic wording, span placement, and suggestion applicability are brittle because the test asserts specific compiler errors or notes in source annotations.
- Feature-gated syntax can change parser, lowering, or type-check paths; removing or stabilizing a feature gate may require revisiting this test.

## Test/Build Signals
- No explicit `//@` mode directive appears, so the default UI compile/check behavior applies.
- Inline diagnostic annotations: 1 total (1 error-oriented, 0 warning-oriented, 0 note/help-oriented by text scan).

## Source-Local Evidence
- Line count: 42; non-empty lines: 38.
- Item count by scan: 5; inline diagnostic count: 1; directive count: 0.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
