# Research: sources/rust/tests/ui/rfcs/rfc-2091-track-caller/const-caller-location.rs

## Purpose
- This Rust UI test focuses on track_caller propagation, restrictions, and caller-location behavior. It is expected to compile and run successfully, using a compact crate to pin compiler behavior for `const-caller-location.rs`.

## Important APIs/Data Structures
- Declared items include 7 consts, 1 fn: `const LOCATION`, `const TRACKED`, `const fn`, `const NESTED`, `const fn`, `const CONTAINED`, `const fn`, `fn main`.
- Notable crate/item attributes: `#[track_caller]`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover runtime assertions/macros: `assert_eq!`.

## Dependencies
- Rust paths pulled into scope: `std::panic::Location`.
- Harness compile flags: `-Zmir-opt-level=4`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `run-pass`; `revisions: default mir-opt`; `[mir-opt] compile-flags: -Zmir-opt-level=4`.

## Risks
- Runtime assertions or drop-order checks can become flaky only if evaluation order, optimization, or panic location behavior changes.
- Caller-location propagation is sensitive to MIR optimization, inlining, shims, trait dispatch, and macro expansion.

## Test/Build Signals
- Compiletest directives: `run-pass`; `revisions: default mir-opt`; `[mir-opt] compile-flags: -Zmir-opt-level=4`.
- No inline `//~` diagnostics were found; success is judged by compile/run mode and assertions.
- Runtime/check assertions or macros observed: `assert_eq!`.

## Source-Local Evidence
- Line count: 41; non-empty lines: 32.
- Item count by scan: 8; inline diagnostic count: 0; directive count: 3.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
