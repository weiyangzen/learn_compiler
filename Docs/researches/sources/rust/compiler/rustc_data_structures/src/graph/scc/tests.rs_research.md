# Research: sources/rust/compiler/rustc_data_structures/src/graph/scc/tests.rs

## Purpose

`graph/scc/tests.rs` provides broad regression coverage for SCC construction, successor DAGs, path-compression states, and annotation propagation.

## Important APIs/Data Structures

- Annotation helpers include `MaxReached`, `Maxes`, `MinMaxIn`, and `MinMaxes`.
- Tests cover diamond graphs, one large SCC, three SCCs, direct `find_state` scenarios, deep linear graphs, max-reachable annotations, minimized bug cases, and min/max-in annotations.
- `bench_sccc` benchmarks SCC computation over repeated graph shapes.

## Control Flow

Tests construct `TestGraph` instances, compute `Sccs`, and assert node-to-SCC mappings, SCC successors, SCC counts, annotation values, or internal state transitions. Some tests manually instantiate `SccsConstruction` to exercise `find_state` path compression edge cases.

## Dependencies

The test module depends on `super::*`, shared `TestGraph`, `IndexVec`, and the test harness benchmark API for `#[bench]`.

## Integration Points

It is included from `scc/mod.rs` and acts as the main safety net for the SCC state machine.

## Risks

Several tests inspect internal implementation details, which is useful for regressions but can make representation changes more expensive. Benchmark availability depends on the compiler test harness configuration.

## Test/Build Signals

`cargo test -p rustc_data_structures graph::scc` should run the unit tests; benchmark runs exercise `bench_sccc` where benches are enabled.
