# Research: sources/ninja/src/state.h

## Purpose
Declares the core mutable build graph container and resource pool abstraction.

## Important APIs/Data Structures
- `Pool` tracks name, depth, current use, and delayed edges.
- `Pool::WeightedEdgeCmp` orders delayed edges by weight and priority.
- `State` stores path-to-node map, pools, edges, global bindings, and default nodes.
- Built-in default and console pools are static.

## Control Flow
The public API supports adding/looking up pools, edges, nodes, inputs, outputs, validations, defaults, resetting build-time state, dumping diagnostics, and computing roots/defaults.

## Dependencies
Includes STL containers plus `eval_env.h`, `graph.h`, `hash_map.h`, and `util.h`.

## Integration Points
Central to manifest parsing, build planning, command evaluation, tools, and missing dependency scanning.

## Risks
The type exposes its containers publicly, so callers can bypass invariants. Raw pointers imply simple lifetime management but no fine-grained ownership safety.

## Test/Build Signals
`state_test.cc`, `manifest_parser_test.cc`, and normal build execution all validate state invariants.
