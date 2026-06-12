# Research: sources/rust/tests/ui/rfcs/rfc-2151-raw-identifiers/attr.rs

## Purpose
- This Rust UI test focuses on raw identifier parsing and name resolution. It is expected to compile and run successfully, using a compact crate to pin compiler behavior for `attr.rs`.

## Important APIs/Data Structures
- Declared items include 2 structs, 1 fn: `struct Test`, `struct Test2`, `fn main`.
- Notable crate/item attributes: `#[r#repr(r#C, r#packed)]`, `#[r#derive(r#Debug)]`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover runtime assertions/macros: `assert_eq!`, `format!`.

## Dependencies
- Rust paths pulled into scope: `std::mem`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `run-pass`.

## Risks
- Runtime assertions or drop-order checks can become flaky only if evaluation order, optimization, or panic location behavior changes.

## Test/Build Signals
- Compiletest directives: `run-pass`.
- No inline `//~` diagnostics were found; success is judged by compile/run mode and assertions.
- Runtime/check assertions or macros observed: `assert_eq!`, `format!`.

## Source-Local Evidence
- Line count: 15; non-empty lines: 12.
- Item count by scan: 3; inline diagnostic count: 0; directive count: 1.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
