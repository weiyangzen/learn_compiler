# Research: sources/rust/tests/ui/rfcs/rfc-2005-default-binding-mode/box.rs

## Purpose
- This Rust UI test focuses on match ergonomics and default binding mode behavior. It is expected to compile and run successfully, using a compact crate to pin compiler behavior for `box.rs`.

## Important APIs/Data Structures
- Declared items include 1 struct, 1 fn: `struct Foo`, `fn main`.
- Notable crate/item attributes: `#![allow(unreachable_patterns)]`, `#![feature(box_patterns)]`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover match arms and pattern checking; runtime assertions/macros: `panic!`.

## Dependencies
- Feature gates/unstable switches: `box_patterns`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `run-pass`.

## Risks
- Feature-gated syntax can change parser, lowering, or type-check paths; removing or stabilizing a feature gate may require revisiting this test.
- Runtime assertions or drop-order checks can become flaky only if evaluation order, optimization, or panic location behavior changes.

## Test/Build Signals
- Compiletest directives: `run-pass`.
- No inline `//~` diagnostics were found; success is judged by compile/run mode and assertions.
- Runtime/check assertions or macros observed: `panic!`.

## Source-Local Evidence
- Line count: 18; non-empty lines: 15.
- Item count by scan: 2; inline diagnostic count: 0; directive count: 1.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
