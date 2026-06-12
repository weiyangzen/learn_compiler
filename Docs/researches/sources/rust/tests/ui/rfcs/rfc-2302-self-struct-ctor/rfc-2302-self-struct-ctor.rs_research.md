# Research: sources/rust/tests/ui/rfcs/rfc-2302-self-struct-ctor/rfc-2302-self-struct-ctor.rs

## Purpose
- This Rust UI test focuses on Self in struct constructors. It is expected to compile and run successfully, using a compact crate to pin compiler behavior for `rfc-2302-self-struct-ctor.rs`.

## Important APIs/Data Structures
- Declared items include 7 structs, 15 fns, 1 type: `struct ST1`, `fn new`, `fn ctor`, `fn pattern`, `struct ST2`, `fn ctor`, `fn pattern`, `struct ST3`, `fn ctor`, `fn pattern`, `struct ST4`, `fn map`, ... plus 11 more.
- Notable crate/item attributes: `#![allow(dead_code)]`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover match arms and pattern checking; runtime assertions/macros: `println!`.

## Dependencies
- Rust paths pulled into scope: `std::fmt::Display`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `run-pass`.

## Risks
- Runtime assertions or drop-order checks can become flaky only if evaluation order, optimization, or panic location behavior changes.

## Test/Build Signals
- Compiletest directives: `run-pass`.
- No inline `//~` diagnostics were found; success is judged by compile/run mode and assertions.
- Runtime/check assertions or macros observed: `println!`.

## Source-Local Evidence
- Line count: 127; non-empty lines: 95.
- Item count by scan: 23; inline diagnostic count: 0; directive count: 1.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
