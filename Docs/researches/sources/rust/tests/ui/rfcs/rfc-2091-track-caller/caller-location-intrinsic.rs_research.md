# Research: sources/rust/tests/ui/rfcs/rfc-2091-track-caller/caller-location-intrinsic.rs

## Purpose
- This Rust UI test focuses on track_caller propagation, restrictions, and caller-location behavior. It is expected to compile and run successfully, using a compact crate to pin compiler behavior for `caller-location-intrinsic.rs`.
- Source comments describe intent: `Location::caller()` in a macro should behave similarly to `file!` and `line!`, / i.e. point to where the macro was invoked, instead of the macro itself..

## Important APIs/Data Structures
- Declared items include 2 fns, 1 macro: `fn codegen_caller_loc`, `macro caller_location_from_macro`, `fn main`.
- Notable crate/item attributes: `#[inline(never)]`, `#[track_caller]`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover runtime assertions/macros: `assert_eq!`.

## Dependencies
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
- Line count: 27; non-empty lines: 23.
- Item count by scan: 3; inline diagnostic count: 0; directive count: 3.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
