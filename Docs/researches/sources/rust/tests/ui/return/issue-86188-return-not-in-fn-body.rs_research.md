# Research: sources/rust/tests/ui/return/issue-86188-return-not-in-fn-body.rs

## Purpose
- This Rust UI test focuses on return typing and diagnostics. It is contains inline expected diagnostics, using a compact crate to pin compiler behavior for `issue-86188-return-not-in-fn-body.rs`.
- Source comments describe intent: Due to a compiler bug, if a return occurs outside of a function body / (e.g. in an AnonConst body), the return value expression would not be / type-checked, leading to an ICE. This test checks that the ICE no.

## Important APIs/Data Structures
- Declared items include 1 const, 1 struct, 1 trait, 4 fns: `const C`, `struct S`, `trait Tr`, `fn foo`, `fn bar`, `fn foo`, `fn main`.
- Diagnostic-bearing constructs are marked by inline `//~` annotations such as `^ ERROR: return statement outside of function body [E0572]`, `^ NOTE: ...not the enclosing function body`, `| NOTE: the return is part of this body...`.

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
- Inline diagnostic annotations: 3 total (1 error-oriented, 0 warning-oriented, 2 note/help-oriented by text scan).

## Source-Local Evidence
- Line count: 41; non-empty lines: 38.
- Item count by scan: 7; inline diagnostic count: 3; directive count: 0.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
