# Research: sources/rust/tests/ui/rfcs/rfc-1445-restrict-constants-in-patterns/feature-gate.rs

## Purpose
- This Rust UI test focuses on structural-match restrictions for constants in patterns. It is expected to type-check successfully, using a compact crate to pin compiler behavior for `feature-gate.rs`.
- Source comments describe intent: Test that use of structural-match traits is only permitted with a feature gate, / and that if a feature gate is supplied, it permits the type to be / used in a match..

## Important APIs/Data Structures
- Declared items include 1 struct, 1 const, 2 fns: `struct Foo`, `const FOO`, `fn main`, `fn eq`.
- Notable crate/item attributes: `#![allow(unused)]`, `#![cfg_attr(with_gate, feature(structural_match))]`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover match arms and pattern checking.

## Dependencies
- Feature gates/unstable switches: `structural_match`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `revisions: with_gate no_gate`; `[with_gate] check-pass`.

## Risks
- Feature-gated syntax can change parser, lowering, or type-check paths; removing or stabilizing a feature gate may require revisiting this test.

## Test/Build Signals
- Compiletest directives: `revisions: with_gate no_gate`; `[with_gate] check-pass`.
- No inline `//~` diagnostics were found; success is judged by compile/run mode and assertions.

## Source-Local Evidence
- Line count: 35; non-empty lines: 27.
- Item count by scan: 4; inline diagnostic count: 0; directive count: 2.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
