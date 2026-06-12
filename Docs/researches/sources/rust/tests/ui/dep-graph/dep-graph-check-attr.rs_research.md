# Research: sources/rust/tests/ui/dep-graph/dep-graph-check-attr.rs

## Purpose
This UI test checks rustc incremental dependency graph behavior for `dep-graph-check-attr`. It uses internal
rustc attributes and query dep-graph flags to assert which compiler queries should be invalidated when
declarations, signatures, attributes, bodies, aliases, or impls change. Source comments add this intent: Test
that using rustc_clean/dirty/if_this_changed/then_this_would_need are forbidden when `-Z query-dep-graph` is
not enabled.

## Important APIs/Data Structures
- feature gates: `rustc_attrs`
- internal rustc attrs: `rustc_clean`, `rustc_if_this_changed`, `rustc_then_this_would_need`
- declared items: fn main (line 9), struct Foo (line 12), type TypeAlias (line 17), trait Use (line 20)

## Control Flow
The UI harness compiles this as an intentionally diagnostic-producing test. Annotated expectations record 4
diagnostic markers, with 4 errors, 0 warnings, 0 help markers, and 0 notes. The invalid or lint-triggering
constructs are expected to produce diagnostics rather than ICEs or silent acceptance.

## Dependencies
- nightly feature gates: `rustc_attrs`
- crate lint/config attrs: `allow(dead_code)`, `allow(unused_variables)`

## Integration Points
- Integrated as a rustc UI test in the `dependency graph` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects to incremental compilation query tracking through `rustc_if_this_changed` and `rustc_then_this_would_need` annotations.

## Risks
- Diagnostic wording, span placement, or the number of emitted notes can drift when compiler internals change, requiring expectation updates while preserving the semantic check.
- The test depends on unstable features, so parser or feature-gate changes can affect both accepted syntax and diagnostic order.
- Dependency graph tests are sensitive to query name changes and to legitimate dep-node edge refinements.

## Test/Build Signals
- harness expectation: `compile-fail`
- expected diagnostics: 4 error markers, 0 warning markers, 0 help markers, 0 note markers
- source size signal: 20 lines
