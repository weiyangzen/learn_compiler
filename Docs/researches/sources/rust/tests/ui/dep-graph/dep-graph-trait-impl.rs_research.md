# Research: sources/rust/tests/ui/dep-graph/dep-graph-trait-impl.rs

## Purpose
This UI test checks rustc incremental dependency graph behavior for `dep-graph-trait-impl`. It uses internal
rustc attributes and query dep-graph flags to assert which compiler queries should be invalidated when
declarations, signatures, attributes, bodies, aliases, or impls change. Source comments add this intent: Test
that when a trait impl changes, fns whose body uses that trait must also be recompiled. These are expected to
yield errors, because changes to `x` affect the BODY of `y`, but not its signature.

## Important APIs/Data Structures
- feature gates: `rustc_attrs`
- internal rustc attrs: `rustc_if_this_changed`, `rustc_then_this_would_need`
- declared items: fn main (line 10), trait Foo (line 12), fn method (line 13), mod x (line 16), impl Foo for char (line 20), impl Foo for u32 (line 22), mod y (line 25), fn with_char (line 29), fn take_foo_with_char (line 34), fn with_u32 (line 39), fn take_foo_with_u32 (line 44), fn take_foo (line 48); 2 more declarations

## Control Flow
The incremental UI harness compiles with query dependency graph instrumentation. Internal attributes mark a
changed item and dependent queries, so expected diagnostics describe whether the dependency edge exists or is
intentionally absent.

## Dependencies
- nightly feature gates: `rustc_attrs`
- imports: `use crate::Foo`; `use crate::y`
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
- directives: `//@ ignore-parallel-frontend dep graph`; `//@ incremental`; `//@ compile-flags: -Z query-dep-graph`
- harness expectation: `incremental compile-fail`
- expected diagnostics: 5 error markers, 0 warning markers, 0 help markers, 0 note markers
- source size signal: 61 lines
