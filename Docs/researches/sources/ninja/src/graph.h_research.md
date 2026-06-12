# Research: sources/ninja/src/graph.h

## Purpose

Declares Ninja dependency graph primitives and the scanners/loaders that reason about dirty state.

## Important APIs/Data Structures

Key structures are `Node`, `Edge`, `EdgeSet`, `ImplicitDepLoader`, `DependencyScan`, `EdgePriorityLess/Greater`, `EdgePriorityQueue`, and `InputsCollector`.

## Control Flow

Nodes track paths, mtimes, existence, dirtiness, dyndep pending status, producing and consuming edges, validation out-edges, and deps-log ids. Edges track rule, pool, inputs, outputs, validations, dyndep node, environment, counts for implicit/order-only subsets, and scheduling metadata.

## Dependencies

Depends on STL containers plus `dyndep.h`, `eval_env.h`, `explanations.h`, `jobserver.h`, `timestamp.h`, and `util.h`.

## Integration Points

Forms the shared contract for manifest parsing, build planning, dependency scanning, graph visualization, deps-log interaction, and command collection.

## Risks

Many fields are public for performance and parser integration, so invariants are maintained by convention. Raw pointers require `State` ownership to remain stable.

## Test/Build Signals

Build signal is broad project compilation; behavior is guarded by `graph_test.cc`, dyndep parser/loader tests, and disk interface stat tests.
