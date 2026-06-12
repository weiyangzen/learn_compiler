# Research: sources/rust/tests/ui/async-await/return-type-notation/normalizing-self-auto-trait-issue-109924.rs

## Purpose
This check-pass UI test exercises return type notation around async trait methods and future bounds in `sources/rust/tests/ui/async-await/return-type-notation/normalizing-self-auto-trait-issue-109924.rs`. It enables `return_type_notation`.

## Important APIs/Data Structures
Named items and implementation surfaces: `bar`, `build`, `main`, `Bar`, `Foo`, `impl Foo for Bar`.
Attributes and feature gates: `feature`.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, `trait implementations`, `generic/lifetime constraints`, `loops and control-flow exits`.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `check-pass`, `revisions: current next`, `ignore-compare-mode-next-solver (explicit revisions)`, `[next] compile-flags: -Znext-solver`, `edition:2021`.

## Integration Points
This file connects to edition-specific parser or lint behavior, nightly feature gating.

## Risks
Key maintenance risks: async lowering changes can alter captured state, auto traits, or future layout; trait solver and opaque type normalization behavior is part of the covered surface; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 22 source lines; 2 `async` tokens; 0 `.await` tokens; 1 attribute lines; 0 inline diagnostic markers.
