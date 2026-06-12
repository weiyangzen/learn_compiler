# Research: sources/rust/tests/ui/async-await/issues/non-async-enclosing-span.rs

## Purpose
This diagnostic UI test exercises a regression scenario for async/await lowering, diagnostics, or borrow checking in `sources/rust/tests/ui/async-await/issues/non-async-enclosing-span.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `do_the_thing`, `main`.
Attributes and feature gates: No crate or item attributes are central beyond ordinary Rust syntax.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, ``.await` suspension points`.
Inline diagnostics/signals: `NOTE this is not `async``, `ERROR `await` is only allowed inside `async` functions`, `^ NOTE only allowed inside `async` functions and blocks`.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `edition:2018`.

## Integration Points
This file connects to edition-specific parser or lint behavior, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; async lowering changes can alter captured state, auto traits, or future layout.

## Test/Build Signals
Signals visible from the source: 11 source lines; 4 `async` tokens; 1 `.await` tokens; 0 attribute lines; 3 inline diagnostic markers.
