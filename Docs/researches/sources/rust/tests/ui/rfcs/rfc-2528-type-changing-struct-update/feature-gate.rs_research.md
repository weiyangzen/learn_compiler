# Research: sources/rust/tests/ui/rfcs/rfc-2528-type-changing-struct-update/feature-gate.rs

## Purpose
- This Rust UI test focuses on type-changing struct update syntax and checking. It is contains inline expected diagnostics, using a compact crate to pin compiler behavior for `feature-gate.rs`.
- Source comments describe intent: gate-test-type_changing_struct_update.

## Important APIs/Data Structures
- Declared items include 3 structs, 2 fns: `struct Machine`, `struct State1`, `struct State2`, `fn update_to_state2`, `fn main`.
- Notable crate/item attributes: `#[derive(Debug)]`, `#[derive(Debug, PartialEq)]`.
- Diagnostic-bearing constructs are marked by inline `//~` annotations such as `^ ERROR type changing struct updating is experimental [E0658]`, `| ERROR mismatched types [E0308]`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover runtime assertions/macros: `assert_eq!`.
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
- Runtime/check assertions or macros observed: `assert_eq!`.

## Source-Local Evidence
- Line count: 29; non-empty lines: 26.
- Item count by scan: 5; inline diagnostic count: 2; directive count: 0.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
