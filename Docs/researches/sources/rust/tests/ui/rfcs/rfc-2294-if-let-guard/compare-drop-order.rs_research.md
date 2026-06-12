# Research: sources/rust/tests/ui/rfcs/rfc-2294-if-let-guard/compare-drop-order.rs

## Purpose
- This Rust UI test focuses on if-let guards in match arms. It is expected to compile and run successfully, using a compact crate to pin compiler behavior for `compare-drop-order.rs`.
- Source comments describe intent: Here is two parts, first one is for basic if let inside the match arm / And second part is for if let guard.

## Important APIs/Data Structures
- Declared items include 1 static, 1 struct, 5 fns: `static A`, `struct D`, `fn make_d`, `fn drop`, `fn if_let_guard`, `fn if_let`, `fn main`.
- Notable crate/item attributes: `#![allow(irrefutable_let_patterns)]`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover match arms and pattern checking; let-pattern control flow; destructor ordering; runtime assertions/macros: `assert_eq!`.

## Dependencies
- Rust paths pulled into scope: `std::sync::Mutex`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `run-pass`; `revisions: edition2015 edition2018 edition2021 edition2024`; `[edition2015] edition:2015`; `[edition2018] edition:2018`; `[edition2021] edition:2021`; `[edition2024] edition:2024`.

## Risks
- Runtime assertions or drop-order checks can become flaky only if evaluation order, optimization, or panic location behavior changes.

## Test/Build Signals
- Compiletest directives: `run-pass`; `revisions: edition2015 edition2018 edition2021 edition2024`; `[edition2015] edition:2015`; `[edition2018] edition:2018`; `[edition2021] edition:2021`; `[edition2024] edition:2024`.
- No inline `//~` diagnostics were found; success is judged by compile/run mode and assertions.
- Runtime/check assertions or macros observed: `assert_eq!`.

## Source-Local Evidence
- Line count: 60; non-empty lines: 51.
- Item count by scan: 7; inline diagnostic count: 0; directive count: 6.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
