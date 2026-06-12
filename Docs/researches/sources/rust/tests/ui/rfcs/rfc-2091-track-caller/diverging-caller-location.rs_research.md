# Research: sources/rust/tests/ui/rfcs/rfc-2091-track-caller/diverging-caller-location.rs

## Purpose
- This Rust UI test focuses on track_caller propagation, restrictions, and caller-location behavior. It is expected to build then fail at runtime, using a compact crate to pin compiler behavior for `diverging-caller-location.rs`.
- Source comments describe intent: ! This test ensures that `#[track_caller]` can be applied directly to diverging functions, as / ! the tracking issue says: https:github.com/rust-lang/rust/issues/47809#issue-292138490. / ! Because the annotated function must diverge and a panic keeps that faster than an infinite loop,.

## Important APIs/Data Structures
- Declared items include 2 fns: `fn doesnt_return`, `fn main`.
- Notable crate/item attributes: `#[track_caller]`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover explicit return expressions; runtime assertions/macros: `panic!`.

## Dependencies
- The file depends primarily on the Rust standard prelude and compiletest harness directives in its own source.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `run-fail`.

## Risks
- Caller-location propagation is sensitive to MIR optimization, inlining, shims, trait dispatch, and macro expansion.

## Test/Build Signals
- Compiletest directives: `run-fail`.
- No inline `//~` diagnostics were found; success is judged by compile/run mode and assertions.
- Runtime/check assertions or macros observed: `panic!`.

## Source-Local Evidence
- Line count: 17; non-empty lines: 14.
- Item count by scan: 2; inline diagnostic count: 0; directive count: 1.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
