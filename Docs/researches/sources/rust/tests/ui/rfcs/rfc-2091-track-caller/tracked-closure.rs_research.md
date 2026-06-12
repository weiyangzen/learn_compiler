# Research: sources/rust/tests/ui/rfcs/rfc-2091-track-caller/tracked-closure.rs

## Purpose
- This Rust UI test focuses on track_caller propagation, restrictions, and caller-location behavior. It is expected to compile and run successfully, using a compact crate to pin compiler behavior for `tracked-closure.rs`.
- Source comments describe intent: `FnMut::call_mut` does not have `#[track_caller]`, / so this will not match / `FnOnce::call_once` does not have `#[track_caller]`.

## Important APIs/Data Structures
- Declared items include 1 type, 9 fns: `type Loc`, `fn mono_invoke_fn`, `fn mono_invoke_fn_once`, `fn dyn_invoke_fn_mut`, `fn dyn_invoke_fn_once`, `fn test_closure`, `fn mono_coroutine`, `fn dyn_coroutine`, `fn test_coroutine`, `fn main`.
- Notable crate/item attributes: `#![feature(stmt_expr_attributes)]`, `#![feature(closure_track_caller)]`, `#![feature(coroutine_trait)]`, `#![feature(coroutines)]`, `#[track_caller]`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover match arms and pattern checking; runtime assertions/macros: `assert_eq!`, `unreachable!`.

## Dependencies
- Rust paths pulled into scope: `std::ops::{Coroutine, CoroutineState}`, `std::pin::Pin`, `std::panic::Location`.
- Feature gates/unstable switches: `stmt_expr_attributes`, `closure_track_caller`, `coroutine_trait`, `coroutines`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `run-pass`.

## Risks
- Feature-gated syntax can change parser, lowering, or type-check paths; removing or stabilizing a feature gate may require revisiting this test.
- Runtime assertions or drop-order checks can become flaky only if evaluation order, optimization, or panic location behavior changes.
- Caller-location propagation is sensitive to MIR optimization, inlining, shims, trait dispatch, and macro expansion.

## Test/Build Signals
- Compiletest directives: `run-pass`.
- No inline `//~` diagnostics were found; success is judged by compile/run mode and assertions.
- Runtime/check assertions or macros observed: `assert_eq!`, `unreachable!`.

## Source-Local Evidence
- Line count: 154; non-empty lines: 129.
- Item count by scan: 10; inline diagnostic count: 0; directive count: 1.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
