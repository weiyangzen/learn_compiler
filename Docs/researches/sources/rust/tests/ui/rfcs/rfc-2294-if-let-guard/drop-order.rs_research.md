# Research: sources/rust/tests/ui/rfcs/rfc-2294-if-let-guard/drop-order.rs

## Purpose
- This Rust UI test focuses on if-let guards in match arms. It is expected to compile and run successfully, using a compact crate to pin compiler behavior for `drop-order.rs`.
- Source comments describe intent: check drop order of temporaries create in match guards. / For normal guards all temporaries are dropped before the body of the arm. / For let guards temporaries live until the end of the arm..

## Important APIs/Data Structures
- Declared items include 1 static, 1 struct, 5 fns: `static A`, `struct D`, `fn make_d`, `fn drop`, `fn if_guard`, `fn if_let_guard`, `fn main`.
- Notable crate/item attributes: `#![allow(irrefutable_let_patterns)]`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover match arms and pattern checking; let-pattern control flow; destructor ordering; runtime assertions/macros: `assert_eq!`.

## Dependencies
- Rust paths pulled into scope: `std::sync::Mutex`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `run-pass`; `revisions: edition2021 edition2024`; `[edition2021] edition:2021`; `[edition2024] edition:2024`.

## Risks
- Runtime assertions or drop-order checks can become flaky only if evaluation order, optimization, or panic location behavior changes.

## Test/Build Signals
- Compiletest directives: `run-pass`; `revisions: edition2021 edition2024`; `[edition2021] edition:2021`; `[edition2024] edition:2024`.
- No inline `//~` diagnostics were found; success is judged by compile/run mode and assertions.
- Runtime/check assertions or macros observed: `assert_eq!`.

## Source-Local Evidence
- Line count: 61; non-empty lines: 51.
- Item count by scan: 7; inline diagnostic count: 0; directive count: 4.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
