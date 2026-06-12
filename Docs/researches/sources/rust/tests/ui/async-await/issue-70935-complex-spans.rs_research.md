# Research: sources/rust/tests/ui/async-await/issue-70935-complex-spans.rs

## Purpose
This diagnostic UI test exercises a regression scenario for async/await lowering, diagnostics, or borrow checking in `sources/rust/tests/ui/async-await/issue-70935-complex-spans.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `baz`, `foo`, `bar`, `main`, `NotSync`, `impl Send for NotSync`, `impl FnMut() -> T) where T: Future<Output=()>`, `impl Future + Send`, `impl Future + Send)`.
Attributes and feature gates: `derive`.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, `async blocks or closures`, ``.await` suspension points`, `trait implementations`, `generic/lifetime constraints`, `unsafe operations or unsafe attributes`, `loops and control-flow exits`.
Inline diagnostics/signals: `^ ERROR `*mut ()` cannot be shared between threads safely`.

## Dependencies
Imports and external crates: `std::future::Future`, `std::marker::PhantomData`.
Compile-test directives: `edition:2018`.

## Integration Points
This file connects to edition-specific parser or lint behavior, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; async lowering changes can alter captured state, auto traits, or future layout; attribute parser and validation changes can affect both acceptance and error recovery; unsafe checking and edition-sensitive unsafe-attribute rules are relevant.

## Test/Build Signals
Signals visible from the source: 30 source lines; 3 `async` tokens; 1 `.await` tokens; 1 attribute lines; 1 inline diagnostic markers.
