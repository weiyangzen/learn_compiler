# Research: sources/rust/tests/ui/dep-graph/dep-graph-dump.rs

## Purpose
This UI test checks rustc incremental dependency graph behavior for `dep-graph-dump`. It uses internal rustc
attributes and query dep-graph flags to assert which compiler queries should be invalidated when declarations,
signatures, attributes, bodies, aliases, or impls change. Source comments add this intent: Test dump-dep-graph
requires query-dep-graph enabled

## Important APIs/Data Structures
- declared items: fn main (line 6)

## Control Flow
The incremental UI harness compiles with query dependency graph instrumentation. Internal attributes mark a
changed item and dependent queries, so expected diagnostics describe whether the dependency edge exists or is
intentionally absent.

## Dependencies
- compile flags: `//@ compile-flags: -Z dump-dep-graph`

## Integration Points
- Integrated as a rustc UI test in the `dependency graph` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects to incremental compilation query tracking through `rustc_if_this_changed` and `rustc_then_this_would_need` annotations.

## Risks
- Diagnostic wording, span placement, or the number of emitted notes can drift when compiler internals change, requiring expectation updates while preserving the semantic check.
- Dependency graph tests are sensitive to query name changes and to legitimate dep-node edge refinements.

## Test/Build Signals
- directives: `//@ incremental`; `//@ compile-flags: -Z dump-dep-graph`
- harness expectation: `incremental compile-fail`
- expected diagnostics: 1 error markers, 0 warning markers, 0 help markers, 0 note markers
- source size signal: 8 lines
