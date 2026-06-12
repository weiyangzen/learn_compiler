# Research: sources/rust/tests/ui/rfcs/rfc-2361-dbg-macro/dbg-macro-ref-impl.rs

## Purpose
- This Rust UI test focuses on dbg! macro semantics. It is expected to type-check successfully, using a compact crate to pin compiler behavior for `dbg-macro-ref-impl.rs`.
- Source comments describe intent: / Check that only `&X: Debug` is required, not `X: Debug`.

## Important APIs/Data Structures
- Declared items include 1 struct, 2 fns: `struct X`, `fn fmt`, `fn main`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover runtime assertions/macros: `dbg!`.

## Dependencies
- Rust paths pulled into scope: `std::fmt::Debug`, `std::fmt::Formatter`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `check-pass`.

## Risks
- Main risk is silent loss of coverage if the minimal code stops exercising the intended compiler path while still compiling.

## Test/Build Signals
- Compiletest directives: `check-pass`.
- No inline `//~` diagnostics were found; success is judged by compile/run mode and assertions.
- Runtime/check assertions or macros observed: `dbg!`.

## Source-Local Evidence
- Line count: 17; non-empty lines: 13.
- Item count by scan: 3; inline diagnostic count: 0; directive count: 1.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
