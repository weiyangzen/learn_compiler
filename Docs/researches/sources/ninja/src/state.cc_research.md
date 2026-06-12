# Research: sources/ninja/src/state.cc

## Purpose
Implements Ninja's in-memory build graph state: pools, edges, nodes, defaults, and reset/dump helpers.

## Important APIs/Data Structures
- `Pool` schedules weighted edges subject to depth and delayed queues.
- Static pools `State::kDefaultPool` and `State::kConsolePool`.
- `State` owns node path map, pools, edges, bindings, and defaults.
- `AddIn`, `AddOut`, and `AddValidation` wire graph relationships.

## Control Flow
`Pool` increments/decrements use for scheduled edges and releases delayed edges in priority/weight order while capacity allows. `State` initializes the phony rule and built-in pools, interns nodes by canonical path, creates edges with ids, rejects duplicate outputs, records defaults, finds roots as outputs with no outgoing edges, and resets dirty/deps visitation state.

## Dependencies
Depends on `state.h`, `edit_distance.h`, `graph.h`, and `util.h`.

## Integration Points
`ManifestParser` populates `State`; `Builder`, tools, missing-deps, and status code inspect it. `ninja.cc` uses defaults and root nodes for target selection.

## Risks
Ownership is raw-pointer based and mostly process-lifetime. Duplicate output errors depend on AddOut ordering. Root detection reports cycles indirectly when no roots exist.

## Test/Build Signals
`state_test.cc` checks basic command evaluation through state-created graph nodes; parser tests exercise most graph construction paths.
