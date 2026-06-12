# Research: sources/rust/tests/ui/rfcs/rfc-2361-dbg-macro/dbg-macro-expected-behavior.rs

## Purpose
- This Rust UI test focuses on dbg! macro semantics. It is expected to compile and run successfully, using a compact crate to pin compiler behavior for `dbg-macro-expected-behavior.rs`.
- Source comments describe intent: Tests ensuring that `dbg!(expr)` has the expected run-time behavior. / as well as some compile time properties we expect. / We can move `a` because it's Copy..

## Important APIs/Data Structures
- Declared items include 3 structs, 2 fns: `struct Unit`, `struct Point`, `struct NoCopy`, `fn main`, `fn f`.
- Notable crate/item attributes: `#![allow(dropping_copy_types)]`, `#[derive(Copy, Clone, Debug)]`, `#[derive(Copy, Clone, Debug, PartialEq)]`, `#[derive(Debug, PartialEq)]`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover runtime assertions/macros: `dbg!`, `assert_eq!`.

## Dependencies
- The file depends primarily on the Rust standard prelude and compiletest harness directives in its own source.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `run-pass`; `check-run-results`.

## Risks
- Runtime assertions or drop-order checks can become flaky only if evaluation order, optimization, or panic location behavior changes.

## Test/Build Signals
- Compiletest directives: `run-pass`; `check-run-results`.
- No inline `//~` diagnostics were found; success is judged by compile/run mode and assertions.
- Runtime/check assertions or macros observed: `dbg!`, `assert_eq!`.

## Source-Local Evidence
- Line count: 69; non-empty lines: 55.
- Item count by scan: 5; inline diagnostic count: 0; directive count: 2.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
