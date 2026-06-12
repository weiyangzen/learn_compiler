# Research: sources/rust/tests/ui/async-await/multiple-lifetimes/ret-impl-trait-one.rs

## Purpose
This diagnostic UI test exercises multiple lifetime relationships captured by async function futures in `sources/rust/tests/ui/async-await/multiple-lifetimes/ret-impl-trait-one.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `async_ret_impl_trait3`, `async_ret_impl_trait1`, `async_ret_impl_trait2`, `main`, `Trait`, `of`, `can`, `impl Trait<'_> for T`, `impl Trait<'a> + 'b`, `impl Trait<'a>`.
Attributes and feature gates: No crate or item attributes are central beyond ordinary Rust syntax.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, `trait implementations`, `generic/lifetime constraints`, `loops and control-flow exits`.
Inline diagnostics/signals: `^ ERROR lifetime may not live long enough`, `^ ERROR captures lifetime that does not appear in bounds`.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `edition:2018`.

## Integration Points
This file connects to edition-specific parser or lint behavior, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; async lowering changes can alter captured state, auto traits, or future layout; trait solver and opaque type normalization behavior is part of the covered surface.

## Test/Build Signals
Signals visible from the source: 31 source lines; 4 `async` tokens; 0 `.await` tokens; 0 attribute lines; 2 inline diagnostic markers.
