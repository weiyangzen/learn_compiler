# Research: sources/rust/tests/ui/rfcs/rfc-3348-c-string-literals/non-ascii.rs

## Purpose
- This Rust UI test focuses on C string literal lexing, typing, and diagnostics. It is expected to compile and run successfully, using a compact crate to pin compiler behavior for `non-ascii.rs`.

## Important APIs/Data Structures
- Declared items include 1 fn: `fn main`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover runtime assertions/macros: `assert_eq!`.

## Dependencies
- The file depends primarily on the Rust standard prelude and compiletest harness directives in its own source.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `run-pass`; `edition: 2021`.

## Risks
- Runtime assertions or drop-order checks can become flaky only if evaluation order, optimization, or panic location behavior changes.

## Test/Build Signals
- Compiletest directives: `run-pass`; `edition: 2021`.
- No inline `//~` diagnostics were found; success is judged by compile/run mode and assertions.
- Runtime/check assertions or macros observed: `assert_eq!`.

## Source-Local Evidence
- Line count: 9; non-empty lines: 8.
- Item count by scan: 1; inline diagnostic count: 0; directive count: 2.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
