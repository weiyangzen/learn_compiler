# Research: sources/rust/tests/ui/rfcs/rfc-1445-restrict-constants-in-patterns/phantom-data-is-structurally-matchable.rs

## Purpose
- This Rust UI test focuses on structural-match restrictions for constants in patterns. It is expected to compile and run successfully, using a compact crate to pin compiler behavior for `phantom-data-is-structurally-matchable.rs`.
- Source comments describe intent: This file checks that `PhantomData` is considered structurally matchable. / A type which is not structurally matchable: / And one that is:.

## Important APIs/Data Structures
- Declared items include 1 fn, 3 structs, 4 consts: `fn main`, `struct NotSM`, `struct SM`, `const CSM`, `const CPD1`, `const CPD2`, `struct Foo`, `const CFOO`.
- Notable crate/item attributes: `#[derive(PartialEq, Eq)]`, `#[derive(PartialEq, Eq, Default)]`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover match arms and pattern checking; runtime assertions/macros: `assert_eq!`.

## Dependencies
- Rust paths pulled into scope: `std::marker::PhantomData`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `run-pass`.

## Risks
- Runtime assertions or drop-order checks can become flaky only if evaluation order, optimization, or panic location behavior changes.

## Test/Build Signals
- Compiletest directives: `run-pass`.
- No inline `//~` diagnostics were found; success is judged by compile/run mode and assertions.
- Runtime/check assertions or macros observed: `assert_eq!`.

## Source-Local Evidence
- Line count: 53; non-empty lines: 41.
- Item count by scan: 8; inline diagnostic count: 0; directive count: 1.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
