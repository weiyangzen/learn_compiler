# Research: sources/rust/tests/ui/async-await/issue-65634-raw-ident-suggestion.rs

## Purpose
This diagnostic UI test exercises a regression scenario for async/await lowering, diagnostics, or borrow checking in `sources/rust/tests/ui/async-await/issue-65634-raw-ident-suggestion.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `r`, `main`, `impl r#async for r#fn`, `impl r#await for r#fn`.
Attributes and feature gates: `allow`.

## Control Flow
Observed control-flow and semantic triggers: `async blocks or closures`, `trait implementations`, `macros or macro expansion`, `loops and control-flow exits`.
Inline diagnostics/signals: `ERROR multiple applicable items in scope`.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `revisions: edition2015 edition2018`, `[edition2015]edition:2015`, `[edition2018]edition:2018`.

## Integration Points
This file connects to edition-specific parser or lint behavior, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; async lowering changes can alter captured state, auto traits, or future layout; trait solver and opaque type normalization behavior is part of the covered surface; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 26 source lines; 3 `async` tokens; 0 `.await` tokens; 1 attribute lines; 1 inline diagnostic markers.
