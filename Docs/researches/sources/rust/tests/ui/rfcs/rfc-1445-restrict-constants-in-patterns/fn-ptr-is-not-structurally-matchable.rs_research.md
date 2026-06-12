# Research: sources/rust/tests/ui/rfcs/rfc-1445-restrict-constants-in-patterns/fn-ptr-is-not-structurally-matchable.rs

## Purpose
- This Rust UI test focuses on structural-match restrictions for constants in patterns. It is contains inline expected diagnostics, using a compact crate to pin compiler behavior for `fn-ptr-is-not-structurally-matchable.rs`.
- Source comments describe intent: This file checks that fn ptrs are *not* considered structurally matchable. / See also rust-lang/rust#63479 and RFC 3535. / A type which is not structurally matchable:.

## Important APIs/Data Structures
- Declared items include 10 fns, 4 structs, 10 consts: `fn main`, `struct NotSM`, `struct SM`, `fn trivial`, `fn sm_to`, `fn not_sm_to`, `fn to_sm`, `fn to_not_sm`, `fn r_sm_to`, `fn r_not_sm_to`, `fn r_to_r_sm`, `fn r_to_r_not_sm`, ... plus 12 more.
- Notable crate/item attributes: `#[derive(PartialEq, Eq)]`.
- Diagnostic-bearing constructs are marked by inline `//~` annotations such as `ERROR behave unpredictably`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover match arms and pattern checking; runtime assertions/macros: `assert_eq!`.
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
- Runtime/check assertions or macros observed: `assert_eq!`.

## Source-Local Evidence
- Line count: 133; non-empty lines: 111.
- Item count by scan: 24; inline diagnostic count: 1; directive count: 0.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
