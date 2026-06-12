# Research: sources/rust/tests/ui/rfcs/rfc-2091-track-caller/tracked-trait-obj.rs

## Purpose
- This Rust UI test focuses on track_caller propagation, restrictions, and caller-location behavior. It is expected to compile and run successfully, using a compact crate to pin compiler behavior for `tracked-trait-obj.rs`.
- Source comments describe intent: The trait method definition is annotated with `#[track_caller]`, / so caller location information will work through a method / call on a trait object.

## Important APIs/Data Structures
- Declared items include 1 trait, 6 fns, 1 const: `trait Tracked`, `fn track_caller_trait_method`, `fn track_caller_not_on_trait_method`, `fn track_caller_through_self`, `fn track_caller_not_on_trait_method`, `fn track_caller_through_self`, `fn main`, `const TRACKED`.
- Notable crate/item attributes: `#[track_caller]`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover runtime assertions/macros: `assert_eq!`.

## Dependencies
- The file depends primarily on the Rust standard prelude and compiletest harness directives in its own source.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `run-pass`.

## Risks
- Runtime assertions or drop-order checks can become flaky only if evaluation order, optimization, or panic location behavior changes.
- Caller-location propagation is sensitive to MIR optimization, inlining, shims, trait dispatch, and macro expansion.

## Test/Build Signals
- Compiletest directives: `run-pass`.
- No inline `//~` diagnostics were found; success is judged by compile/run mode and assertions.
- Runtime/check assertions or macros observed: `assert_eq!`.

## Source-Local Evidence
- Line count: 61; non-empty lines: 53.
- Item count by scan: 8; inline diagnostic count: 0; directive count: 1.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
