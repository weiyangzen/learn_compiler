# Research: sources/rust/tests/ui/rfcs/rfc-0107-bind-by-move-pattern-guards/bind-by-move-no-guards.rs

## Purpose
- This Rust UI test focuses on move bindings across match patterns and guards. It is expected to compile and run successfully, using a compact crate to pin compiler behavior for `bind-by-move-no-guards.rs`.
- Source comments describe intent: Adaptation of existing ui test (from way back in / rust-lang/rust#2329), that starts passing with this feature in / place..

## Important APIs/Data Structures
- Declared items include 1 fn: `fn main`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover match arms and pattern checking; runtime assertions/macros: `panic!`, `assert!`.

## Dependencies
- Rust paths pulled into scope: `std::sync::mpsc::channel`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `run-pass`.

## Risks
- Runtime assertions or drop-order checks can become flaky only if evaluation order, optimization, or panic location behavior changes.

## Test/Build Signals
- Compiletest directives: `run-pass`.
- No inline `//~` diagnostics were found; success is judged by compile/run mode and assertions.
- Runtime/check assertions or macros observed: `panic!`, `assert!`.

## Source-Local Evidence
- Line count: 19; non-empty lines: 16.
- Item count by scan: 1; inline diagnostic count: 0; directive count: 1.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
