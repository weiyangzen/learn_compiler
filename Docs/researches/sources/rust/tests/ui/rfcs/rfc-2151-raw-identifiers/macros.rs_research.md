# Research: sources/rust/tests/ui/rfcs/rfc-2151-raw-identifiers/macros.rs

## Purpose
- This Rust UI test focuses on raw identifier parsing and name resolution. It is expected to compile and run successfully, using a compact crate to pin compiler behavior for `macros.rs`.

## Important APIs/Data Structures
- Declared items include 3 macros, 1 fn: `macro r`, `macro old_macro`, `macro test_pat_match`, `fn main`.
- Notable crate/item attributes: `#![feature(decl_macro)]`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover match arms and pattern checking; runtime assertions/macros: `println!`, `assert_eq!`.

## Dependencies
- Feature gates/unstable switches: `decl_macro`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `run-pass`.

## Risks
- Feature-gated syntax can change parser, lowering, or type-check paths; removing or stabilizing a feature gate may require revisiting this test.
- Runtime assertions or drop-order checks can become flaky only if evaluation order, optimization, or panic location behavior changes.

## Test/Build Signals
- Compiletest directives: `run-pass`.
- No inline `//~` diagnostics were found; success is judged by compile/run mode and assertions.
- Runtime/check assertions or macros observed: `println!`, `assert_eq!`.

## Source-Local Evidence
- Line count: 38; non-empty lines: 29.
- Item count by scan: 4; inline diagnostic count: 0; directive count: 1.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
