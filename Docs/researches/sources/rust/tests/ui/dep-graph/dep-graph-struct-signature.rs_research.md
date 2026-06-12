# Research: sources/rust/tests/ui/dep-graph/dep-graph-struct-signature.rs

## Purpose
This UI test checks rustc incremental dependency graph behavior for `dep-graph-struct-signature`. It uses
internal rustc attributes and query dep-graph flags to assert which compiler queries should be invalidated
when declarations, signatures, attributes, bodies, aliases, or impls change. Source comments add this intent:
Test cases where a changing struct appears in the signature of fns and methods. these are valid dependencies
The fields change, not the type itself.

## Important APIs/Data Structures
- feature gates: `rustc_attrs`
- internal rustc attrs: `rustc_if_this_changed`, `rustc_then_this_would_need`
- declared items: fn main (line 11), struct WillChange (line 14), struct WontChange (line 19), mod signatures (line 25), trait Bar (line 31), fn do_something (line 33), fn some_fn (line 38), fn new_foo (line 42), impl WillChange (line 47), fn new (line 50), impl WillChange (line 54), fn method (line 57); 7 more declarations

## Control Flow
The incremental UI harness compiles with query dependency graph instrumentation. Internal attributes mark a
changed item and dependent queries, so expected diagnostics describe whether the dependency edge exists or is
intentionally absent.

## Dependencies
- nightly feature gates: `rustc_attrs`
- imports: `use crate::WillChange`; `use crate::WontChange`
- compile flags: `//@ compile-flags: -Z query-dep-graph`
- crate lint/config attrs: `allow(dead_code)`, `allow(unused_variables)`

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
- expected diagnostics: 22 error markers, 0 warning markers, 0 help markers, 0 note markers
- source size signal: 87 lines
