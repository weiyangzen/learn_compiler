# Research: sources/rust/compiler/rustc_data_structures/src/graph/dominators/tests.rs

## Purpose

`graph/dominators/tests.rs` validates dominator computation on small synthetic graphs and published algorithm examples.

## Important APIs/Data Structures

- Tests include `diamond`, `paper`, `paper_slt`, `immediate_dominator`, and `transitive_dominator`.
- They use the shared `TestGraph` from `graph/tests.rs`.
- Assertions cover immediate dominators and direct/transitive dominance relationships.

## Control Flow

Each test constructs a dense directed graph from edge pairs and a start node, computes `dominators`, and asserts expected idoms or dominance predicates. The paper examples exercise nontrivial cycles and unreachable node handling.

## Dependencies

The tests depend on `super::*` from the dominators module and `super::super::tests::TestGraph`.

## Integration Points

They are compiled via `#[cfg(test)] mod tests` in the dominators module and serve as direct regression coverage for the algorithm.

## Risks

The tests are small and deterministic; they do not stress very large graphs or malformed graph trait implementations. They also depend on `TestGraph` returning successors/predecessors consistent with the input edge set.

## Test/Build Signals

`cargo test -p rustc_data_structures dominators` should run these tests. Failures usually indicate idom computation, reachability, or interval dominance regression.
