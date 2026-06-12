# Research: sources/rust/tests/ui/rfcs/rfc-1445-restrict-constants-in-patterns/issue-63479-match-fnptr.rs

## Purpose
- This Rust UI test focuses on structural-match restrictions for constants in patterns. It is contains inline expected diagnostics, using a compact crate to pin compiler behavior for `issue-63479-match-fnptr.rs`.
- Source comments describe intent: The actual regression test from #63479. (Including this because my / first draft at fn-ptr-is-structurally-matchable.rs failed to actually / cover the case this hit; I've since expanded it accordingly, but the.

## Important APIs/Data Structures
- Declared items include 2 structs, 3 fns, 1 type, 2 consts: `struct A`, `fn eq`, `type Fn`, `fn my_fn`, `const TEST`, `const TEST2`, `struct B`, `fn main`.
- Notable crate/item attributes: `#[derive(Eq)]`, `#[inline]`.
- Diagnostic-bearing constructs are marked by inline `//~` annotations such as `^ ERROR behave unpredictably`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover match arms and pattern checking; runtime assertions/macros: `println!`, `panic!`.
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
- Runtime/check assertions or macros observed: `println!`, `panic!`.

## Source-Local Evidence
- Line count: 41; non-empty lines: 34.
- Item count by scan: 8; inline diagnostic count: 1; directive count: 0.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
