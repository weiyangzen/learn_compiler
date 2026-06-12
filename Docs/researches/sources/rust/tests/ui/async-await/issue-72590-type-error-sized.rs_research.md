# Research: sources/rust/tests/ui/async-await/issue-72590-type-error-sized.rs

## Purpose
This diagnostic UI test exercises a regression scenario for async/await lowering, diagnostics, or borrow checking in `sources/rust/tests/ui/async-await/issue-72590-type-error-sized.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `frob`, `myfn`, `main`, `Foo`, `Bar`, `impl Foo`, `impl Bar`.
Attributes and feature gates: No crate or item attributes are central beyond ordinary Rust syntax.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, `trait implementations`, `loops and control-flow exits`.
Inline diagnostics/signals: `ERROR cannot find`, `ERROR the size`.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `edition:2018`.

## Integration Points
This file connects to edition-specific parser or lint behavior, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; async lowering changes can alter captured state, auto traits, or future layout.

## Test/Build Signals
Signals visible from the source: 22 source lines; 2 `async` tokens; 0 `.await` tokens; 0 attribute lines; 3 inline diagnostic markers.
