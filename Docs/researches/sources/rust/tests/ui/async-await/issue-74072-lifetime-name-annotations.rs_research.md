# Research: sources/rust/tests/ui/async-await/issue-74072-lifetime-name-annotations.rs

## Purpose
This diagnostic UI test exercises a regression scenario for async/await lowering, diagnostics, or borrow checking in `sources/rust/tests/ui/async-await/issue-74072-lifetime-name-annotations.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `async_fn`, `async_closure`, `async_closure_explicit_return_type`, `async_block`, `main`, `impl Future<Output=&i32>`.
Attributes and feature gates: No crate or item attributes are central beyond ordinary Rust syntax.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, `async blocks or closures`, `trait implementations`, `loops and control-flow exits`.
Inline diagnostics/signals: `ERROR cannot assign to `*x` because it is borrowed`, `^ ERROR lifetime may not live long enough`, `| ERROR temporary value dropped while borrowed`.

## Dependencies
Imports and external crates: `std::future::Future`.
Compile-test directives: `edition:2018`.

## Integration Points
This file connects to edition-specific parser or lint behavior, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; async lowering changes can alter captured state, auto traits, or future layout.

## Test/Build Signals
Signals visible from the source: 40 source lines; 5 `async` tokens; 0 `.await` tokens; 0 attribute lines; 8 inline diagnostic markers.
