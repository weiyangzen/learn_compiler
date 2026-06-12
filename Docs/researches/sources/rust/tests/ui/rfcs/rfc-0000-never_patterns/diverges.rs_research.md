# Research: sources/rust/tests/ui/rfcs/rfc-0000-never_patterns/diverges.rs

## Purpose
- This Rust UI test focuses on never pattern parsing, type checking, reachability, and binding behavior. It is expected to type-check successfully, using a compact crate to pin compiler behavior for `diverges.rs`.
- Source comments describe intent: A never pattern alone diverges. / Ensures this typechecks because of divergence and not the type of the match expression. / Note: divergence is not detected for async fns when the `!` is in the argument (#120240)..

## Important APIs/Data Structures
- Declared items include 7 fns, 1 enum: `fn main`, `enum Void`, `fn never_arg`, `fn never_arg_returns_anything`, `fn ref_never_arg`, `fn never_let`, `fn never_match`, `fn async_let`.
- Notable crate/item attributes: `#![feature(never_patterns)]`, `#![allow(incomplete_features)]`, `#![deny(unreachable_patterns)]`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover match arms and pattern checking; explicit return expressions; async function lowering; unsafe function or ABI boundaries; runtime assertions/macros: `println!`.

## Dependencies
- Feature gates/unstable switches: `never_patterns`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `check-pass`; `edition: 2018`.

## Risks
- Feature-gated syntax can change parser, lowering, or type-check paths; removing or stabilizing a feature gate may require revisiting this test.

## Test/Build Signals
- Compiletest directives: `check-pass`; `edition: 2018`.
- No inline `//~` diagnostics were found; success is judged by compile/run mode and assertions.
- Runtime/check assertions or macros observed: `println!`.

## Source-Local Evidence
- Line count: 38; non-empty lines: 29.
- Item count by scan: 8; inline diagnostic count: 0; directive count: 2.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
