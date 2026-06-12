# Research: sources/rust/tests/ui/async-await/issue-64130-3-other.rs

## Purpose
This diagnostic UI test exercises a regression scenario for async/await lowering, diagnostics, or borrow checking in `sources/rust/tests/ui/async-await/issue-64130-3-other.rs`. It enables `auto_traits, negative_impls`.

## Important APIs/Data Structures
Named items and implementation surfaces: `is_qux`, `bar`, `baz`, `main`, `Foo`, `Qux`, `bound`, `that`, `impl !Qux for Foo`.
Attributes and feature gates: `feature`.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, ``.await` suspension points`, `trait implementations`, `generic/lifetime constraints`, `loops and control-flow exits`.
Inline diagnostics/signals: `^ ERROR the trait bound `Foo: Qux` is not satisfied in `impl Future<Output = ()>``.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `edition:2018`.

## Integration Points
This file connects to edition-specific parser or lint behavior, nightly feature gating, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; async lowering changes can alter captured state, auto traits, or future layout; trait solver and opaque type normalization behavior is part of the covered surface; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 27 source lines; 3 `async` tokens; 1 `.await` tokens; 2 attribute lines; 1 inline diagnostic markers.
