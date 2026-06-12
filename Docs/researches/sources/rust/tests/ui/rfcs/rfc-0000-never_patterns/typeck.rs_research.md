# Research: sources/rust/tests/ui/rfcs/rfc-0000-never_patterns/typeck.rs

## Purpose
- This Rust UI test focuses on never pattern parsing, type checking, reachability, and binding behavior. It is expected to type-check successfully, using a compact crate to pin compiler behavior for `typeck.rs`.
- Source comments describe intent: The classic use for empty types. / Check we only accept `!` where we want to. / Don't accept on a non-empty type..

## Important APIs/Data Structures
- Declared items include 1 enum, 5 fns, 1 struct: `enum Void`, `fn main`, `fn safe_unwrap_result`, `fn never_pattern_typeck_fail`, `fn never_pattern_typeck_pass`, `struct Unsized`, `fn not_sized`.
- Notable crate/item attributes: `#![feature(never_patterns)]`, `#![allow(incomplete_features)]`, `#[derive(Copy, Clone)]`, `#[cfg(fail)]`, `#[cfg(pass)]`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover match arms and pattern checking.

## Dependencies
- Feature gates/unstable switches: `never_patterns`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `revisions: pass fail`; `[pass] check-pass`; `[fail] check-fail`.

## Risks
- Feature-gated syntax can change parser, lowering, or type-check paths; removing or stabilizing a feature gate may require revisiting this test.

## Test/Build Signals
- Compiletest directives: `revisions: pass fail`; `[pass] check-pass`; `[fail] check-fail`.
- No inline `//~` diagnostics were found; success is judged by compile/run mode and assertions.

## Source-Local Evidence
- Line count: 136; non-empty lines: 126.
- Item count by scan: 7; inline diagnostic count: 0; directive count: 3.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
