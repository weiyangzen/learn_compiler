# Research: sources/rust/tests/ui/dep-graph/dep-graph-trait-impl-two-traits.rs

## Purpose
This UI test checks rustc incremental dependency graph behavior for `dep-graph-trait-impl-two-traits`. It uses
internal rustc attributes and query dep-graph flags to assert which compiler queries should be invalidated
when declarations, signatures, attributes, bodies, aliases, or impls change. Source comments add this intent:
Test that adding an impl to a trait `Foo` does not affect functions that only use `Bar`, so long as they do
not have methods in common.

## Important APIs/Data Structures
- feature gates: `rustc_attrs`
- internal rustc attrs: `rustc_if_this_changed`, `rustc_then_this_would_need`
- declared items: fn main (line 10), trait Foo (line 12), fn foo (line 13), trait Bar (line 16), fn bar (line 17), mod x (line 20), impl Foo for char (line 24), impl Bar for char (line 26), mod y (line 29), fn call_bar (line 33), mod z (line 38), fn z (line 42)

## Control Flow
The incremental UI harness compiles with query dependency graph instrumentation. Internal attributes mark a
changed item and dependent queries, so expected diagnostics describe whether the dependency edge exists or is
intentionally absent.

## Dependencies
- nightly feature gates: `rustc_attrs`
- imports: `use crate::{Foo, Bar}`; `use crate::y`
- compile flags: `//@ compile-flags: -Z query-dep-graph`
- crate lint/config attrs: `allow(warnings)`

## Integration Points
- Integrated as a rustc UI test in the `dependency graph` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects to incremental compilation query tracking through `rustc_if_this_changed` and `rustc_then_this_would_need` annotations.

## Risks
- Diagnostic wording, span placement, or the number of emitted notes can drift when compiler internals change, requiring expectation updates while preserving the semantic check.
- The test depends on unstable features, so parser or feature-gate changes can affect both accepted syntax and diagnostic order.
- Dependency graph tests are sensitive to query name changes and to legitimate dep-node edge refinements.

## Test/Build Signals
- directives: `//@ incremental`; `//@ compile-flags: -Z query-dep-graph`
- harness expectation: `incremental compile-fail`
- expected diagnostics: 2 error markers, 0 warning markers, 0 help markers, 0 note markers
- source size signal: 45 lines
