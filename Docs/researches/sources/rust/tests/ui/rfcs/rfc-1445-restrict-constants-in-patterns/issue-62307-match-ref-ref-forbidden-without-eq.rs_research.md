# Research: sources/rust/tests/ui/rfcs/rfc-1445-restrict-constants-in-patterns/issue-62307-match-ref-ref-forbidden-without-eq.rs

## Purpose
- This Rust UI test focuses on structural-match restrictions for constants in patterns. It is contains inline expected diagnostics, using a compact crate to pin compiler behavior for `issue-62307-match-ref-ref-forbidden-without-eq.rs`.
- Source comments describe intent: RFC 1445 introduced `#[structural_match]`; this attribute must / appear on the `struct`/`enum` definition for any `const` used in a / pattern..

## Important APIs/Data Structures
- Declared items include 1 struct, 2 fns, 2 consts: `struct B`, `fn eq`, `fn main`, `const RR_B0`, `const RR_B1`.
- Notable crate/item attributes: `#[derive(Debug)]`.
- Diagnostic-bearing constructs are marked by inline `//~` annotations such as `^ NOTE `B` must be annotated with `#[derive(PartialEq)]` to be usable in patterns`, `| NOTE `B` must be annotated with `#[derive(PartialEq)]` to be usable in patterns`, `^ NOTE the `PartialEq` trait must be derived, manual `impl`s are not sufficient`, `| NOTE the `PartialEq` trait must be derived, manual `impl`s are not sufficient`, `^ NOTE constant defined here`, `... plus 3 more`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover match arms and pattern checking; runtime assertions/macros: `println!`.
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
- Inline diagnostic annotations: 8 total (1 error-oriented, 0 warning-oriented, 7 note/help-oriented by text scan).
- Runtime/check assertions or macros observed: `println!`.

## Source-Local Evidence
- Line count: 47; non-empty lines: 41.
- Item count by scan: 5; inline diagnostic count: 8; directive count: 0.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
