# Research: sources/rust/tests/ui/rfcs/rfc-0000-never_patterns/120240-async-fn-never-arg.rs

## Purpose
- This Rust UI test focuses on never pattern parsing, type checking, reachability, and binding behavior. It is serves as a compile-test regression case, using a compact crate to pin compiler behavior for `120240-async-fn-never-arg.rs`.
- Source comments describe intent: Divergence is not detected. / Divergence is detected.

## Important APIs/Data Structures
- Declared items include 3 fns, 1 enum: `fn main`, `enum Void`, `fn async_never`, `fn async_let`.
- Notable crate/item attributes: `#![feature(never_patterns)]`, `#![allow(incomplete_features)]`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover async function lowering.

## Dependencies
- Feature gates/unstable switches: `never_patterns`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `edition: 2018`; `known-bug: #120240`.

## Risks
- Feature-gated syntax can change parser, lowering, or type-check paths; removing or stabilizing a feature gate may require revisiting this test.

## Test/Build Signals
- Compiletest directives: `edition: 2018`; `known-bug: #120240`.
- No inline `//~` diagnostics were found; success is judged by compile/run mode and assertions.

## Source-Local Evidence
- Line count: 16; non-empty lines: 12.
- Item count by scan: 4; inline diagnostic count: 0; directive count: 2.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
