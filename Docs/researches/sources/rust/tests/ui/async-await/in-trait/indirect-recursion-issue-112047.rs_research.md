# Research: sources/rust/tests/ui/async-await/in-trait/indirect-recursion-issue-112047.rs

## Purpose
This diagnostic UI test exercises async functions in traits and their desugared return-position future behavior in `sources/rust/tests/ui/async-await/in-trait/indirect-recursion-issue-112047.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `main`, `first`, `second`, `requires`, `A`, `First`, `Second`, `impl First for A`.
Attributes and feature gates: No crate or item attributes are central beyond ordinary Rust syntax.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, `async blocks or closures`, ``.await` suspension points`, `trait implementations`, `generic/lifetime constraints`, `loops and control-flow exits`.
Inline diagnostics/signals: `^ ERROR recursion in an async fn requires boxing`.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `edition: 2021`.

## Integration Points
This file connects to edition-specific parser or lint behavior, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; async lowering changes can alter captured state, auto traits, or future layout; trait solver and opaque type normalization behavior is part of the covered surface.

## Test/Build Signals
Signals visible from the source: 35 source lines; 6 `async` tokens; 4 `.await` tokens; 0 attribute lines; 1 inline diagnostic markers.
