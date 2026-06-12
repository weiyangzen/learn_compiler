# Research: sources/rust/tests/ui/rfcs/rfc-0000-never_patterns/use-bindings.rs

## Purpose
- This Rust UI test focuses on never pattern parsing, type checking, reachability, and binding behavior. It is expected to type-check successfully, using a compact crate to pin compiler behavior for `use-bindings.rs`.

## Important APIs/Data Structures
- Declared items include 1 enum, 1 fn: `enum Void`, `fn main`.
- Notable crate/item attributes: `#![feature(never_patterns)]`, `#![allow(incomplete_features)]`, `#[derive(Copy, Clone)]`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover match arms and pattern checking; runtime assertions/macros: `println!`.

## Dependencies
- Feature gates/unstable switches: `never_patterns`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `check-pass`.

## Risks
- Feature-gated syntax can change parser, lowering, or type-check paths; removing or stabilizing a feature gate may require revisiting this test.

## Test/Build Signals
- Compiletest directives: `check-pass`.
- No inline `//~` diagnostics were found; success is judged by compile/run mode and assertions.
- Runtime/check assertions or macros observed: `println!`.

## Source-Local Evidence
- Line count: 29; non-empty lines: 24.
- Item count by scan: 2; inline diagnostic count: 0; directive count: 1.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
