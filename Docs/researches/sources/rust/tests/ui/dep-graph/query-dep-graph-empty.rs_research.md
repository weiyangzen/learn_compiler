# Research: sources/rust/tests/ui/dep-graph/query-dep-graph-empty.rs

## Purpose
This UI test checks rustc incremental dependency graph behavior for `query-dep-graph-empty`. It uses internal
rustc attributes and query dep-graph flags to assert which compiler queries should be invalidated when
declarations, signatures, attributes, bodies, aliases, or impls change. Source comments add this intent: This
file is intentionally left empty to reproduce issue #153199. rustc used to ICE when generating a dependency
graph for an empty file because early queries would panic when unwrapping an uninitialized graph.

## Important APIs/Data Structures
- The file is intentionally small and mainly consists of test expressions and harness annotations rather than reusable public APIs.

## Control Flow
The UI harness expects this source to build pass without running a binary. Compilation success proves that
parsing, expansion, lowering, resolution, and type checking accept the constructs in the file.

## Dependencies
- compile flags: `//@ compile-flags: -Zquery-dep-graph --crate-type lib`

## Integration Points
- Integrated as a rustc UI test in the `dependency graph` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects to incremental compilation query tracking through `rustc_if_this_changed` and `rustc_then_this_would_need` annotations.

## Risks
- A false pass could hide regressions if the test stops exercising the intended construct while still compiling; keep the central declarations and calls live.
- Dependency graph tests are sensitive to query name changes and to legitimate dep-node edge refinements.

## Test/Build Signals
- directives: `//@ build-pass`; `//@ compile-flags: -Zquery-dep-graph --crate-type lib`; `//@ edition: 2021`
- harness expectation: `build-pass`
- expected diagnostics: none inline in this source
- source size signal: 7 lines
