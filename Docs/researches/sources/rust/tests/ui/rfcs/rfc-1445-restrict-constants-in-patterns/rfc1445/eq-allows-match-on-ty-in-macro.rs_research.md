# Research: sources/rust/tests/ui/rfcs/rfc-1445-restrict-constants-in-patterns/rfc1445/eq-allows-match-on-ty-in-macro.rs

## Purpose
- This Rust UI test focuses on structural-match restrictions for constants in patterns. It is expected to compile and run successfully, using a compact crate to pin compiler behavior for `eq-allows-match-on-ty-in-macro.rs`.

## Important APIs/Data Structures
- Declared items include 1 macro, 1 const, 1 fn: `macro foo`, `const FOO`, `fn main`.
- Notable crate/item attributes: `#![allow(dead_code)]`, `#[$attr]`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover match arms and pattern checking.

## Dependencies
- The file depends primarily on the Rust standard prelude and compiletest harness directives in its own source.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `run-pass`.

## Risks
- Runtime assertions or drop-order checks can become flaky only if evaluation order, optimization, or panic location behavior changes.

## Test/Build Signals
- Compiletest directives: `run-pass`.
- No inline `//~` diagnostics were found; success is judged by compile/run mode and assertions.

## Source-Local Evidence
- Line count: 23; non-empty lines: 19.
- Item count by scan: 3; inline diagnostic count: 0; directive count: 1.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
