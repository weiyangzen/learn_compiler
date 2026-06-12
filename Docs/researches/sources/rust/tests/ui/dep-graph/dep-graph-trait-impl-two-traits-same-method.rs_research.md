# Research: sources/rust/tests/ui/dep-graph/dep-graph-trait-impl-two-traits-same-method.rs

## Purpose
This UI test checks rustc incremental dependency graph behavior for `dep-graph-trait-impl-two-traits-same-
method`. It uses internal rustc attributes and query dep-graph flags to assert which compiler queries should
be invalidated when declarations, signatures, attributes, bodies, aliases, or impls change. Source comments
add this intent: Test that adding an impl to a trait `Foo` DOES affect functions that only use `Bar` if they
have methods in common.

## Important APIs/Data Structures
- feature gates: `rustc_attrs`
- internal rustc attrs: `rustc_if_this_changed`, `rustc_then_this_would_need`
- declared items: fn main (line 11), trait Foo (line 13), fn method (line 14), trait Bar (line 17), fn method (line 18), mod x (line 21), impl Foo for u32 (line 25), impl Bar for char (line 27), mod y (line 30), fn with_char (line 34), mod z (line 39), fn z (line 43)

## Control Flow
The incremental UI harness compiles with query dependency graph instrumentation. Internal attributes mark a
changed item and dependent queries, so expected diagnostics describe whether the dependency edge exists or is
intentionally absent.

## Dependencies
- nightly feature gates: `rustc_attrs`
- imports: `use crate::{Foo, Bar}`; `use crate::y`
- compile flags: `//@ compile-flags: -Z query-dep-graph`
- crate lint/config attrs: `allow(dead_code)`, `allow(unused_imports)`

## Integration Points
- Integrated as a rustc UI test in the `dependency graph` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects to incremental compilation query tracking through `rustc_if_this_changed` and `rustc_then_this_would_need` annotations.

## Risks
- Diagnostic wording, span placement, or the number of emitted notes can drift when compiler internals change, requiring expectation updates while preserving the semantic check.
- The test depends on unstable features, so parser or feature-gate changes can affect both accepted syntax and diagnostic order.
- Dependency graph tests are sensitive to query name changes and to legitimate dep-node edge refinements.

## Test/Build Signals
- directives: `//@ ignore-parallel-frontend dep graph`; `//@ incremental`; `//@ compile-flags: -Z query-dep-graph`
- harness expectation: `incremental compile-fail`
- expected diagnostics: 2 error markers, 0 warning markers, 0 help markers, 0 note markers
- source size signal: 46 lines
