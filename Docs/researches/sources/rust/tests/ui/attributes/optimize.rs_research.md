# Research: sources/rust/tests/ui/attributes/optimize.rs

## Purpose
This diagnostic UI test exercises attribute parsing, placement, validation, expansion, or diagnostics in `sources/rust/tests/ui/attributes/optimize.rs`. It enables `optimize_attribute, stmt_expr_attributes`.

## Important APIs/Data Structures
Named items and implementation surfaces: `invalid`, `valid`, `main`, `async_block`, `async_fn`, `F`, `impl F`, `impl Future<Output = ()>`.
Attributes and feature gates: `feature`, `deny`, `allow`, `optimize`.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, `async blocks or closures`, `trait implementations`.
Inline diagnostics/signals: `ERROR attribute cannot be used on`.

## Dependencies
Imports and external crates: `std::future::Future`.
Compile-test directives: `edition: 2018`.

## Integration Points
This file connects to edition-specific parser or lint behavior, nightly feature gating, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; async lowering changes can alter captured state, auto traits, or future layout; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 42 source lines; 2 `async` tokens; 0 `.await` tokens; 11 attribute lines; 4 inline diagnostic markers.
