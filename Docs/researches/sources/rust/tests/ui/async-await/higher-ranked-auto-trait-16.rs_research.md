# Research: sources/rust/tests/ui/async-await/higher-ranked-auto-trait-16.rs

## Purpose
This known-bug UI test exercises higher-ranked lifetimes, normalization, and auto-trait reasoning for async futures in `sources/rust/tests/ui/async-await/higher-ranked-auto-trait-16.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `assert_send`, `commit_if_ok`, `operation`, `main`, `Ctxt`, `impl AsyncFnOnce(&mut Ctxt<'a>))`.
Attributes and feature gates: `derive`.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, `async blocks or closures`, ``.await` suspension points`, `trait implementations`, `macros or macro expansion`, `generic/lifetime constraints`, `loops and control-flow exits`.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `edition: 2021`, `revisions: assumptions no_assumptions`, `[assumptions] compile-flags: -Zhigher-ranked-assumptions`, `[assumptions] known-bug: unknown`, `[no_assumptions] known-bug: #110338`.

## Integration Points
This file connects to edition-specific parser or lint behavior.

## Risks
Key maintenance risks: async lowering changes can alter captured state, auto traits, or future layout; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 23 source lines; 3 `async` tokens; 2 `.await` tokens; 1 attribute lines; 0 inline diagnostic markers.
