# Research: sources/rust/tests/ui/rfcs/rfc-2091-track-caller/track-caller-ffi.rs

## Purpose
- This Rust UI test focuses on track_caller propagation, restrictions, and caller-location behavior. It is expected to compile and run successfully, using a compact crate to pin compiler behavior for `track-caller-ffi.rs`.

## Important APIs/Data Structures
- Declared items include 4 fns: `fn rust_track_caller_ffi_test_nested_tracked`, `fn rust_track_caller_ffi_test_tracked`, `fn rust_track_caller_ffi_test_untracked`, `fn main`.
- Notable crate/item attributes: `#[track_caller]`, `#[track_caller] // UB if we did not have this!`, `#[no_mangle]`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover unsafe function or ABI boundaries; runtime assertions/macros: `assert_eq!`.

## Dependencies
- Rust paths pulled into scope: `std::panic::Location`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `run-pass`.

## Risks
- Runtime assertions or drop-order checks can become flaky only if evaluation order, optimization, or panic location behavior changes.
- ABI/linkage details are platform-sensitive; compiletest revisions or target filters must guard unsupported configurations.
- Caller-location propagation is sensitive to MIR optimization, inlining, shims, trait dispatch, and macro expansion.

## Test/Build Signals
- Compiletest directives: `run-pass`.
- No inline `//~` diagnostics were found; success is judged by compile/run mode and assertions.
- Runtime/check assertions or macros observed: `assert_eq!`.

## Source-Local Evidence
- Line count: 53; non-empty lines: 44.
- Item count by scan: 4; inline diagnostic count: 0; directive count: 1.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
